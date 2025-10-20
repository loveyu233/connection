# Go Connection Library

这是一个 Go 语言的库，提供了与 `etcd` 和 `RocketMQ` 交互的便捷方法。
常用的redis和mysql连接集成在[https://github.com/loveyu233/gb](https://github.com/loveyu233/gb)中

## 功能特性

- 轻松初始化 `etcd` 和 `RocketMQ` 客户端。
- 支持 `etcd` 和 `RocketMQ` 的多种配置选项。
- 提供简单的 `etcd` 分布式锁接口。
- 提供发送和接收 `RocketMQ` 消息的方法。

## 安装

```bash
go get github.com/loveyu233/connection
```

## 使用方法

### Etcd

#### 初始化

```go
import (
	"log"
	"time"

	"github.com/loveyu233/connection"
)

func main() {
	err := connection.InitEtcd(
		connection.WithEtcdEndpointsOpt([]string{"127.0.0.1:2379"}),
		connection.WithEtcdDialTimeoutOpt(5*time.Second),
	)
	if err != nil {
		log.Fatalf("failed to init etcd: %v", err)
	}
}
```

#### 分布式锁

```go
import (
	"context"
	"log"

	"github.com/loveyu233/connection"
)

func main() {
	// ... 初始化 Etcd ...

	mutex, err := connection.InsEtcd.NewLock("/my-lock")
	if err != nil {
		log.Fatalf("failed to create lock: %v", err)
	}

	ctx := context.Background()

	// 获取锁
	if err := mutex.Lock(ctx); err != nil {
		log.Fatalf("failed to acquire lock: %v", err)
	}

	log.Println("acquired lock")

	// ... 执行业务逻辑 ...

	// 释放锁
	if err := mutex.Unlock(ctx); err != nil {
		log.Fatalf("failed to release lock: %v", err)
	}

	log.Println("released lock")
}
```

### RocketMQ

#### 初始化

```go
import (
	"log"

	"github.com/loveyu233/connection"
)

func main() {
	config := connection.InitRocketMQConfig(
		"127.0.0.1:8081",
		"my-consumer-group",
		"your-access-key",
		"your-access-secret",
		[]string{"my-topic"},
	)

	if err := config.GetProduct(); err != nil {
		log.Fatalf("failed to get producer: %v", err)
	}

	if err := config.GetConsumer("my-topic", "*", 0); err != nil {
		log.Fatalf("failed to get consumer: %v", err)
	}
}
```

#### 发送和接收消息

```go
import (
	"context"
	"log"
	"time"

	"github.com/apache/rocketmq-clients/golang/v5"
	"github.com/loveyu233/connection"
)

func main() {
	// ... 初始化 RocketMQ ...

	ctx := context.Background()

	// 发送消息
	msg := golang.NewMessage("my-topic", []byte("hello world"))
	receipts, err := connection.InsRocketMQ.SendMsg(ctx, *msg)
	if err != nil {
		log.Printf("failed to send message: %v", err)
	} else {
		log.Printf("sent message: %v", receipts)
	}

	// 接收消息
	time.Sleep(time.Second * 1) // 等待消费者准备好
	messages, err := connection.InsRocketMQ.CaptureMsg(ctx, 1, 10*time.Second)
	if err != nil {
		log.Printf("failed to receive message: %v", err)
	} else {
		for _, msg := range messages {
			log.Printf("received message: %s", string(msg.Body))
		}
	}
}
```

## 贡献

欢迎为此项目做出贡献。请随时提交 Pull Request 或创建 Issue。

## 许可证

[MIT](./LICENSE)
