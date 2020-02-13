## 3.1 Spring是如何处理事务的
即@Transactional注解是如何起作用的.
### 3.1.1 注册BeanDefinition的阶段
xml扫描过后，发现把所有BeanDefinition打印出来，发现有一个bean叫做“proxyTargetClass=false; optimize=false; opaque=false; exposeProxy=false; frozen=false”，他实际上是一个InfrastructureAdvisorAutoProxyCreator.

### 3.1.2 创建bean的阶段
从AbstractApplicationContext.refresh()开始读，发现finishBeanFactoryInitialization()方法中处理了根据BeanDefinition创建bean的部分.
继续设置断点发现创建好的bean(TestService.class)经过AbstractAutowireCapableBeanFactory.initializeBean(final String beanName, final Object bean, RootBeanDefinition mbd)调用后变成了一个Proxy.具体调用方法是：
AbstractAutowireCapableBeanFactory.applyBeanPostProcessorsAfterInitialization(),继而调用其子类的
InfrastructureAdvisorAutoProxyCreator.postProcessAfterInitialization().最后调用AbstractAutoProxyCreator.wrapIfNecessary()方法。

wrapIfNecessary()方法中先获取全局的advice,发现有一个advice是BeanFactoryTransactionAttributeSourceAdvisor（估计是@EnableTransactionManagement注解起的作用）.现在要做的是，把BeanFactoryTransactionAttributeSourceAdvisor织入目标bean（TestService）中.