```
func main() {
	bean := new(TestBean)
	bean.Val = "test"
	bean.Version = 123
	fmt.Println(updateInLock(bean))
}

type TestBean struct {
	Val     string
	Version int64
}

const Lua = `
	if redis.call("get",KEYS[1]) == ARGV[1] then
		return redis.call("del",KEYS[1])
	else
		return 0
	end
`

func updateInLock(bean *TestBean) error {
	rdb := dal.RDB

	lockKey := "test_lock"
	random := fmt.Sprint(rand.Int())

	//1 循环拿锁
	count := 0
	for {
		//1.1 使用SETNX命令，原子性的拿锁和设置锁的过期时间，以及给锁设置一个随机数防止多实例的问题
		lock, err := rdb.SetNX(lockKey, random, time.Second*10).Result()
		if err != nil {
			return err
		}

		//1.2 拿到锁，跳出循环
		if lock {
			break
		}

		//1.3 拿锁失败，sleep一会，再重试，如果重试一定次数返回失败
		count++
		if count > 5 {
			return errors.New("retry get lock max")
		}
		time.Sleep(time.Millisecond * 50)
	}

	//2 使用defer方式，解锁，且解锁使用lua脚本进行原子性解锁
	defer rdb.Eval(Lua, []string{lockKey}, random)

	//3 获取旧数据，对比version，防止上游高并发请求由于网络等因素导致较旧数据比最新数据晚到覆盖最新数据
	res, err := rdb.Get("test").Result()
	if err != nil {
		if err != redis.Nil {
			return err
		}
	} else {
		old := new(TestBean)
		if err := json.Unmarshal([]byte(res), old); err != nil {
			return err
		}

		if old.Version >= bean.Version {
			return nil
		}
	}

	//4 将新数据存到redis中
	v, err := json.Marshal(bean)
	rdb.Set("test", string(v), time.Minute * 1)
	return nil
}
```

1.1 使用SETNX命令进行原子性的操作，redis中不存在指定的key，才会set成功，如果已经存在值了，说明已经有别人拿到锁正在进行操作；且设置了一个随机数作为key的值，这样防止多实例操作时出问题，比如不用随机数，A实例set值为1，但是A出了一些问题导致处理卡顿或者怎样，锁key的过期时间到了，redis释放了这个key， B实例set值1成功，B还在处理，但是这时A恢复了，并处理完毕，释放了key这个锁，其他实例就能在B处理的同时进行处理，数据就脏了；最后，原子性的设置过期时间，防止拿到锁后，线程处理出问题一直不释放锁，导致其他线程饥饿。

1.2 拿到锁，就跳出循环。

1.3 如果拿锁失败，就是SETNX值失败，表示此时这个key已经有值，别人正拿了锁，且没释放，在处理数据，sleep极短时间，进行重试，且重试的次数也不能一直尝试下去，到了最大次数就返回错误。

2. 使用defer的方式释放锁，这个是golang的语法特性，即使后面代码处理出了异常，也能让锁释放；释放锁使用lua脚本进行释放，redis从2.6.0版本开始支持lua脚本，保证操作的原子性，lua脚本中处理逻辑是拿锁这个key的value值，和本次处理生成的随机数进行对比，如果值一样，说明是该线程操作上的锁，执行锁的释放，就是删除key，如果值不一样，说明这个锁不是该线程操作上的锁，不要去释放。

3. 获取在redis中的旧数据，如果没数据，肯定之前没操作过；如果有旧数据，对比新旧数据的version，如果redis中的数据的version大，说明本次传入的数据是旧值了，不再操作。

4. 将新数据保存到redis中。