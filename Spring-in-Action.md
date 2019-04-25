# Spring in Action

## DI

### Spring容器

- 负责创建、装配Java Bean
- Bean默认为单例
- 各种类型的上下文，初始化扫描装配相关配置下的Bean
  - ClasspathApplicationContext
  - XmlApplicationContext
  - FilepathApplicationContext

### 三种依赖注入的方式

- Auto scanning
- JavaConfig
- ~~xml~~

### DI 相关的注解

- @Component/@Named 声明本类可以用于注入，是被Spring容器管理的Java Bean

- @Atuowired/@Injected 注入对象

  - 修饰类的属性
  - 修饰构造函数，注入构造参数
  - 修饰方法，注入方法参数

- @Configuration 出了自动扫描Components，本类还提供额外的依赖注入信息

  - 比如需要注入第三方库中的类，没法在第三方库中加@Component注解
  - @ComponentScan 配合@Configuration注解，自动扫描包下的@Component类

- @Bean 被@Configuration修饰的类中，修饰类的方法，对外提供Java Bean

  - 作用域

    - Singleton 单例整个应用只要一个实例（默认）
    - Prototype 每次都新建一个实例
    - Session 每个会话创建一个实例

    > “在Web应用中，如果能够实例化在会话和请求范围内共享的bean，那将是非常有价值的事情。例如，在典型的电子商务应用中，可能会有一个bean代表用户的购物车。如果购物车是单例的话，那么将会导致所有的用户都会向同一个购物车中添加商品。另一方面，如果购物车是原型作用域的，那么在应用中某一个地方往购物车中添加商品，在应用的另外一个地方可能就不可用了，因为在这里注入的是另外一个原型作用域的购物车。”
    >
    > 摘录来自: [美] Craig Walls 沃尔斯. “Spring实战（第4版）。” Apple Books. 

    - Request 每个请求创建一个实例

- @Import(AConfig.class,BConfig.class) 让两个JavaConfig方式产生关联

- @Profile("dev")  profiles.active=dev 根据配置环境产生Bean

- @Primary/@Qualifier 消除歧义

- @Conditional  条件化创建Bean

## AOP

### AOP的类型

- Spring AOP
- ~~AspectJ~~