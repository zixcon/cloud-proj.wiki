#### Q1: 
        Java Config @Bean not autowired in other @Configuration class
     A1:
        原因：LifecycleBeanPostProcessor 重写了spring对Bean的生命周期管理，这里要么不实例化LifecycleBeanPostProcessor，要么静态处理
>    @Bean
    public static LifecycleBeanPostProcessor lifecycleBeanPostProcessor() {
        return new LifecycleBeanPostProcessor();
    }
        参见：https://stackoverflow.com/questions/15539485/specifying-shiros-lifecyclebeanpostprocessor-in-programmatic-spring-configurat


