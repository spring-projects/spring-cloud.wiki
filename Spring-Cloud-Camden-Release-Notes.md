Spring Cloud Camden builds on Spring Boot 1.4.x.

# Known Issues

## Spring Cloud Netflix Known Issues

Zuul now uses uses Apache Http Client as the default rather than the Ribbon Rest Client. There is a issue where the client object is created for every request and may have a performance impact. The following is a workaround for the Apache Client:
```
// other annotations like @EnableZuulProxy
@SpringBootApplication
@RibbonClients(defaultConfiguration = {RibbonClientConfiguration.class, DefaultConfig.class})
public class DemoapachehttpclientcreateApplication {
	public static void main(String[] args) {
		SpringApplication.run(DemoapachehttpclientcreateApplication.class, args);
	}
}
class DefaultConfig {
	@Bean
	public RibbonLoadBalancingHttpClient ribbonLoadBalancingHttpClient(IClientConfig config, RetryHandler retryHandler) {
		RibbonLoadBalancingHttpClient client = new RibbonLoadBalancingHttpClient();
		client.initWithNiwsConfig(config);
		client.setRetryHandler(retryHandler);
		return client;
	}
}
```

For `OkHttp` replace `RibbonLoadBalancingHttpClient` with `OkHttpLoadBalancingClient`.

# New projects

It adds the following new projects:

## Spring Cloud Contract

- 2016/09/14 - Updated to version `1.0.0.RC1` [(issues)](https://github.com/spring-cloud/spring-cloud-contract/milestone/3?closed=1)
- 2016/08/29 - Released version `1.0.0.M2` ([M1 issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/1?closed=1), [M2 issues](https://github.com/spring-cloud/spring-cloud-contract/milestone/2?closed=1))

What you always need is confidence in pushing new features into a new application or service in a distributed system. This project provides support for Consumer Driven Contracts and service schemas in Spring applications, covering a range of options for writing tests, publishing them as assets, asserting that a contract is kept by producers and consumers, for HTTP and message-based interactions.

The migration guide between milestones is available [here](https://github.com/spring-cloud/spring-cloud-contract/wiki/1.0.0-Migration-Guides)

# Existing projects

It has the following changes from existing applications

## Spring Cloud Stream

- 2016/09/14 - Updated to version `Brooklyn.RC1` [(issues)](https://github.com/spring-cloud/spring-cloud-stream/milestone/12?closed=1)
- 2016/08/29 - Updated to version `Brooklyn.M1`

You can check out the detailed [release notes here](https://github.com/spring-cloud/spring-cloud-stream-starters/wiki/Brooklyn-Release-Notes)

## Spring Cloud Bus

- 2016/09/14 - Updated to version `1.2.0.RC1` [(issues)](https://github.com/spring-cloud/spring-cloud-bus/milestone/16?closed=1)
- 2016/08/29 - Updated to version `1.2.0.M1` [(issues)](https://github.com/spring-cloud/spring-cloud-bus/milestone/14?closed=1).

## Spring Cloud Config

- 2016/09/14 - Updated to version `1.2.0.RC1` [(issues)](https://github.com/spring-cloud/spring-cloud-config/milestone/23?closed=1)
 2016/08/29 - Updated to version `1.2.0.M1` [(issues)](https://github.com/spring-cloud/spring-cloud-config/milestone/20?closed=1).

Notable changes:

- Vault based repository
- Documentation updates
- Placeholder resolution fixes


## Spring Cloud Netflix

- 2016/09/14 - Updated to version `1.2.0.RC1` [(issues)](https://github.com/spring-cloud/spring-cloud-netflix/milestone/27?closed=1)
- 2016/08/29 - Updated to version `1.2.0.M1` [(issues)](https://github.com/spring-cloud/spring-cloud-netflix/milestone/22?closed=1)

Notable changes:

- Customize Ribbon component classes using properties
- Feign upgrade (moves to community maintained openfeign)
- Zuul fixes


## Spring Cloud Consul

- 2016/09/14 - Updated to version `1.1.0.RC1` [(issues)](https://github.com/spring-cloud/spring-cloud-consul/milestone/10?closed=1)
- 2016/08/29 - Updated to version `1.1.0.M1` [(issues)](https://github.com/spring-cloud/spring-cloud-consul/milestone/9?closed=1)

Notable changes:

- Documentation updates
- Consul Bus rewritten as a Stream Binder


## Spring Cloud CLI

- Not released yet - Updated to version `1.2.0.RC1`
[(issues)](https://github.com/spring-cloud/spring-cloud-cli/milestone/9?closed=1)

Notable changes:

- Created launcher (via `spring cloud` cli command)
