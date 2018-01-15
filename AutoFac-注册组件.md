
# 每个组件都暴露一个或多个使用ContainerBuilder上的As()方法连接的服务。
//创建与哪个组件/服务注册的构建器。
var builder = new ContainerBuilder();

//注册暴露接口的类型...
builder.RegisterType<ConsoleLogger>().As<ILogger>();

//注册您创建的对象的实例...
var output = new StringWriter();
builder.RegisterInstance(output).As<TextWriter>();

//注册执行以创建对象的表达式...
builder.Register(c => new ConfigReader("Testsection")).As<IConfigReader>();

//构建容器来完成注册并准备对象解析。
var container = builder.Build();

//现在您可以使用Autofac解决服务问题。例如，这一行将执行注册到IConfigReader服务的lambda表达式。
using(var scope = container.BeginLifetimeScope())
{
  var reader = container.Resolve<IConfigReader>();
}