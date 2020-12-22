&emsp;&emsp;记录一次使用golang读写文件遇到的几个重要问题吧，不仅仅是golang的知识点，更多是对文件的操作和pb的通用知识点。

&emsp;&emsp;简单说下背景，可以理解为一个生产者消费者逻辑，一个协程作为生产者，生成一个pb结构的数据，然后写到文件中；另一个协程作为消费者，从文件中读数据，然后解析成pb格式，打印出来。

1. pb写入到文件中要注意，因为pb是二进制格式的，读取的时候如果按照无脑的行读方式不支持，无脑的行读方式是根据换行符来获取每行数据的，但是pb是二进制的格式，解析出来有问题；因此需要先获取pb数据的长度，然后先写入长度，再写入pb数据，这样每次读取的时候，先读取长度，然后根据长度计算出应该读取的offset，把pb的数据读出来。

2. 读取写入直接操作文件性能低，使用bufio先操作内存，写的时候先往缓冲区中写，写到一定量把这些数据一波写入文件；读的时候先把文件读指定数量的数据到缓冲区中，缓冲区都操作完了再次读文件读到缓冲区中，这样读写都可以减少直接对文件的操作，提高效率。不过有几个坑，写入的时候如果不写满或者手动flush，不会写入文件，服务挂掉可能这部分就丢了，下面的代码示例写的时候没用bufio；读的时候默认读4096字节的数据（可以指定），但是业务逻辑中再操作缓冲区的数据会有数据截断的问题，比如如果一个pb的长度+数据有4100字节，这次bufio的缓冲区中的数据就是不全的，需要接着读文件。

```
func newWriter(dir, name string) (*Writer, error) {
	if err := os.MkdirAll(dir, os.ModePerm); err != nil {
		return nil, err
	}
	path := filepath.Join(dir, name)
	f, err := os.OpenFile(path, os.O_CREATE|os.O_RDWR|os.O_APPEND, 0666) //打开文件，权限根据情况
	if err != nil {
		return nil, err
	}
	return &Writer{
		f: f,
	}, nil
}

type Writer struct {
	f *os.File
}

//因为pb文件不支持random access，需要先写入数据的长度，再写入数据
func (w *Writer) Write(data *test_pb.TestData) error {
	dataBuf, err := proto.Marshal(data)
	if err != nil {
		return err
	}
	v := uint32(len(dataBuf))
	lenBuf := make([]byte, 4)
	binary.LittleEndian.PutUint32(lenBuf, v)
	content := append(lenBuf, dataBuf...) //写入的内容为 长度+body
	_, err = w.f.Write(content)           //函数已经执行了reset，所有系统调用都是原子的，append操作也是
	if err != nil {
		return err
	}
	return nil
}

func (w *Writer) Close() {
	_ = w.f.Close()
}

func newReader(dir, name string) (*Reader, error) {
	if err := os.MkdirAll(dir, os.ModePerm); err != nil {
		return nil, err
	}
	path := filepath.Join(dir, name)
	f, err := os.OpenFile(path, os.O_RDONLY, 0666)
	if err != nil {
		return nil, err
	}
	b := bufio.NewReaderSize(f, 50)
	return &Reader{
		f: f,
		b: b,
	}, nil
}

type Reader struct {
	f *os.File
	b *bufio.Reader
}

func (r *Reader) readBufIO(size int) ([]byte, int64, error) {
	buf := make([]byte, size)
	readSize, err := r.b.Read(buf)
	if err != nil {
		return nil, 0, err
	}
	for readSize < size { //没有读完，继续读，只有缓冲区不足的时候才会走这里
		remainBuf := make([]byte, size-readSize)
		remainSize, err := r.b.Read(remainBuf)
		if err != nil {
			return nil, 0, err
		}
		buf = append(buf[0:readSize], remainBuf...)
		readSize += remainSize
	}
	return buf, int64(readSize), nil
}

func (r *Reader) Read(offset int64) (*test_pb.TestData, int64, error) {
	lenBuf, lenSize, err := r.readBufIO(4)
	if err != nil {
		return nil, 0, err
	}
	length := binary.LittleEndian.Uint32(lenBuf)
	offset += lenSize

	bodyBuf, bodySize, err := r.readBufIO(int(length))
	if err != nil {
		return nil, 0, err
	}
	offset += bodySize

	data := new(test_pb.TestData)
	if err := proto.Unmarshal(bodyBuf, data); err != nil {
		return nil, 0, err
	}
	return data, offset, nil
}

func (r *Reader) Close() {
	_ = r.Close
}

func main() {
	dir := "./"
	name := "my_test"

	writer, err := newWriter(dir, name)
	if err != nil {
		fmt.Println(err)
		return
	}

	time.Sleep(time.Second)

	reader, err := newReader(dir, name)
	if err != nil {
		fmt.Println(err)
		return
	}

	//读的协程
	go func() {
		var offset int64
		var err error
		var data *test_pb.TestData
		for {
			data, offset, err = reader.Read(offset)
			if err != nil {
				if err == io.EOF {
					time.Sleep(time.Millisecond * 100)
					continue
				} else {
					fmt.Println(err)
					return
				}
			}
			if data != nil {
				fmt.Println("读出数据", data.UserID, data.Name)
			}
		}
	}()

	//写的协程
	go func() {
		for i := 0; i < 10; i++ {
			data := &test_pb.TestData{
				UserID: int64(i),
				Name:   fmt.Sprintf("我是测试用户%d，啦啦啦啦啦啦啦", i),
			}
			if err := writer.Write(data); err != nil {
				fmt.Println(err)
				return
			}
			fmt.Println("写入数据", data.UserID, data.Name)
		}
	}()

	time.Sleep(time.Second * 5)
	reader.Close()
	writer.Close()
}
```
