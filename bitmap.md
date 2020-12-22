[漫画，什么是bitmap算法](https://juejin.cn/post/6844903769201704973)

[bitmap原理及运用](https://www.cnblogs.com/dragonsuc/p/10993938.html)

```
//简单运用，将5个数据使用bitmap存
ret := make([]byte, 12)
ret[0] = uint8(0) //int8占用8个bit=1byte
ret[1] = uint8(2) //int8占用8个bit=1byte
binary.LittleEndian.PutUint32(ret[2:], uint32(123)) //int32占用32个bit=4byte
binary.LittleEndian.PutUint32(ret[6:], uint32(3434)) //int32占用32个bit=4byte
binary.LittleEndian.PutUint32(ret[10:], uint16(444)) //int16占用16个bit=2byte
```