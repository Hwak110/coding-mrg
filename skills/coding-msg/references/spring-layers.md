# Spring 分层

业务代码按 `controller`、`service`、`service.impl`、`config`、`common` 和 `dto` 组织。持久化接口与实现放入 `repository` 和 `repository.impl`。协议处理与框架适配保留独立包，调用方向通过明确接口表达。

先沿真实入口查看调用链，确认每段代码负责什么。常见 Web 写入路径为 Controller → 应用 Service → 领域对象与 Repository。项目已有端口与适配器等架构时，按现有依赖方向放置代码。纯中间件模块按实际入口和扩展点组织。

| 位置 | 职责 |
| --- | --- |
| Controller | HTTP 路由、请求绑定和格式校验。调用用例，将结果转换成响应 DTO 和状态码。按项目约定在 `@ControllerAdvice` 等边界转换业务错误。 |
| Service | 编排业务用例，处理跨对象规则、业务权限和依赖调用。在需要事务的用例入口设置事务，检查代理、回滚及外部副作用。 |
| 领域对象 | 维护自身状态与业务规则。也要考虑绕过 HTTP 的消息和定时任务入口。 |
| Repository | 封装查询、写入、映射及持久化细节。对外提供用例需要的数据操作，HTTP 状态码和业务流程留给相应的上层。 |

- 常见分层中，Controller 直接写库、Service 返回 `ResponseEntity`、Repository 决定业务流程，都应追溯到具体调用点并核对设计依据。简单查询沿用项目已有查询路径。
- 按风险选择验证。Web 测试验证绑定和响应，领域测试验证状态规则，Service 测试验证编排，真实 Spring 与数据库集成测试验证事务回滚或查询行为。
