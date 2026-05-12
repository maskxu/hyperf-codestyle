# Hyperf 注解速查表

## HTTP Server 注解

```php
<?php
use Hyperf\HttpServer\Annotation\AutoController;
use Hyperf\HttpServer\Annotation\Controller;
use Hyperf\HttpServer\Annotation\RequestMapping;
use Hyperf\HttpServer\Annotation\GetMapping;
use Hyperf\HttpServer\Annotation\PostMapping;
use Hyperf\HttpServer\Annotation\PutMapping;
use Hyperf\HttpServer\Annotation\DeleteMapping;

// 自动路由（类上标记后，方法自动映射）
#[AutoController(prefix: "/user")]
class UserController
{
    // GET /user/list
    #[GetMapping(path: "/list")]
    public function list() {}

    // POST /user/create
    #[PostMapping(path: "/create")]
    public function create() {}

    // PUT /user/update
    #[PutMapping(path: "/update")]
    public function update() {}

    // DELETE /user/delete
    #[DeleteMapping(path: "/delete")]
    public function delete() {}
}

// 手动路由（更灵活，支持分组）
#[Controller(prefix: "/api/v1/user")]
class UserApiController
{
    #[RequestMapping(path: "/profile", methods: ["GET", "POST"])]
    public function profile() {}
}
```

## 依赖注入注解

```php
<?php
use Hyperf\Di\Annotation\Inject;
use Hyperf\Di\Annotation\Value;
use Hyperf\Di\Annotation\ConfigBean;
use Hyperf\Di\Annotation\CallBefore;
use Hyperf\Di\Annotation\CallAfter;

// 注入服务
#[Inject]
protected UserService $userService;

// 注入单个配置值（支持字符串、数组等）
#[Value("key.in.config")]
protected string $apiKey;

// 注入完整配置类（推荐，类型安全）
#[ConfigBean("databases")]
protected array $dbConfig;

// AOP 切面
#[Aspect]
class MyAspect
{
    #[Before]
    public function before() {}

    #[After]
    public function after() {}
}
```

## 事件监听注解

```php
<?php
use Hyperf\Event\Annotation\Listener;
use Hyperf\Event\Annotation\Subscriber;

// 事件监听器
#[Listener]
class UserLoginListener
{
    // 监听优先级，数字越大越先执行
    public $listenTo = UserLoginEvent::class;

    public function process(object $event) {}
}

// 事件订阅器（在一个类中监听多个事件）
#[Subscriber]
class UserSubscriber
{
    public function subscribe(): array
    {
        return [
            UserLoginEvent::class  => 'onLogin',
            UserLogoutEvent::class => 'onLogout',
        ];
    }

    public function onLogin(UserLoginEvent $event) {}
    public function onLogout(UserLogoutEvent $event) {}
}
```

## 命令行注解

```php
<?php
use Hyperf\Command\Annotation\Command;
use Hyperf\Command\Command as BaseCommand;

#[Command]
class InitDbCommand extends BaseCommand
{
    protected ?string $signature = "db:init {--force : 强制初始化}";

    protected ?string $description = "初始化数据库";

    public function handle()
    {
        $force = (bool) $this->input->getOption('force');
        // ...
    }
}
```

## 缓存注解

```php
<?php
use Hyperf\Cache\Annotation\Cacheable;
use Hyperf\Cache\Annotation\CacheEvict;
use Hyperf\Cache\Annotation\CachePut;

// 读取缓存（TTL 单位：秒）
#[Cacheable(prefix: "user", ttl: 3600)]
public function getUser(int $id): array
{
    return User::find($id)->toArray();
}

// 清除缓存
#[CacheEvict(prefix: "user")]
public function deleteUser(int $id): bool {}

// 更新缓存
#[CachePut(prefix: "user", ttl: 3600)]
public function updateUser(int $id, array $data): array {}
```

## 协程注解

```php
<?php
use Hyperf\Coroutine\Annotation\Coroutine;

// 自动创建协程
#[Coroutine]
public function fetchAll(): array
{
    $results = [];
    foreach ($ids as $id) {
        $results[] = $this->httpClient->get("/user/{$id}");
    }
    return $results; // 自动等待所有协程
}

// 并发执行（推荐）
public function concurrent(): array
{
    return Coroutine::map(function ($id) {
        return $this->httpClient->get("/user/{$id}");
    }, $ids);
}
```

## 异常处理注解

```php
<?php
use Hyperf\ExceptionHandler\Annotation\ExceptionHandler;
use App\Exception\BusinessException;

// 异常处理器
#[ExceptionHandler]
class AppExceptionHandler
{
    public function handle(Throwable $throwable): ?ResponseInterface
    {
        if ($throwable instanceof BusinessException) {
            return $this->response->json([
                'code' => $throwable->getCode(),
                'msg'  => $throwable->getMessage(),
                'data' => null,
            ]);
        }
        return null; // 继续由其他处理器处理
    }

    public function isValid(Throwable $throwable): bool
    {
        return true;
    }
}
```

## 事务注解

```php
<?php
use Hyperf\Database\Annotation\Transactional;

// 自动事务
#[Transactional]
public function createUserWithProfile(array $data): User
{
    $user = User::create($data);
    Profile::create(['user_id' => $user->id]);
    return $user;
}
```

## 验证注解

```php
<?php
use Hyperf\Validation\Annotation\UseValidated;
use Hyperf\HttpServer\Contract\RequestInterface;

// 方法级别验证
#[UseValidated]
public function store(StoreUserRequest $request)
{
    // 自动验证，失败抛 ValidationException
}

// 自定义规则
public function rules(): array
{
    return [
        'name'  => 'required|string|max:50',
        'email' => 'required|email|unique:users,email',
        'age'   => 'nullable|integer|min:0|max:150',
    ];
}
```