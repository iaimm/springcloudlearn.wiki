1. 要启用bootstrap.yml，需要添加以下依赖 spring-cloud-starter-bootstrap
2. 实践 springboot-3.3.5===>springcloud2023.0.1=======>alibaba-nacos-2022.0.0.0
3. 启动内嵌的tomcat-需要添加spring-boot-starter-we依赖
4. 实现feign的负载均衡，@FeignClient(name="register-nacos-service")需要保证以下依赖的顺序
   spring-cloud-starter-loadbalancer 在spring-cloud-starter-openfeign的前面
   spring-cloud-starter-openfeign在spring-cloud-starter-alibaba-nacos-discoverry的前面
5. Ribbon与loadBalancer互斥
6.spring.spplication.name + profiles.active + file-extension = dataId, 命名空间位UUID

