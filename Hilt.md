https://developer.android.com/training/dependency-injection/hilt-android

Hilt application class
All apps that use Hilt must contain an Application class that is annotated with @HiltAndroidApp.

@HiltAndroidApp triggers Hilt's code generation, including a base class for your application that serves as the application-level dependency container.

This generated Hilt component is attached to the Application object's lifecycle and provides dependencies to it. Additionally, it is the parent component of the app, which means that other components can access the dependencies that it provides.
App 의 lifecycle 에 붙어서 inject 될 것들을 제공한다. 


Inject dependencies into Android classes
Once Hilt is set up in your Application class and an application-level component is available, Hilt can provide dependencies to other Android classes that have the @AndroidEntryPoint annotation:
@AndroidEntryPoint 가 있는 곳에 주입 가능함.. 가능한거는 아래 것들만 가능
@AndroidEntryPoint
class ExampleActivity : AppCompatActivity() { ... }
Hilt currently supports the following Android classes:

Application (by using @HiltAndroidApp)
ViewModel (by using @HiltViewModel)
Activity
Fragment
View
Service
BroadcastReceiver



Inject interface instances with @Binds
Consider the AnalyticsService example. If AnalyticsService is an interface, then you cannot constructor-inject it. Instead, provide Hilt with the binding information by creating an abstract function annotated with @Binds inside a Hilt module.

The @Binds annotation tells Hilt which implementation to use when it needs to provide an instance of an interface.

The annotated function provides the following information to Hilt:

The function return type tells Hilt what interface the function provides instances of.
The function parameter tells Hilt which implementation to provide.

interface 는 bind로



Inject instances with @Provides
Interfaces are not the only case where you cannot constructor-inject a type. Constructor injection is also not possible if you don't own the class because it comes from an external library (classes like Retrofit, OkHttpClient, or Room databases), or if instances must be created with the builder pattern.

Consider the previous example. If you don't directly own the AnalyticsService class, you can tell Hilt how to provide instances of this type by creating a function inside a Hilt module and annotating that function with @Provides.

The annotated function supplies the following information to Hilt:

The function return type tells Hilt what type the function provides instances of.
The function parameters tell Hilt the dependencies of the corresponding type.
The function body tells Hilt how to provide an instance of the corresponding type. Hilt executes the function body every time it needs to provide an instance of that type.

external library 등은 provides 로 

scope 
Scoping a binding to a component can be costly because the provided object stays in memory until that component is destroyed. Minimize the use of scoped bindings in your application. It is appropriate to use component-scoped bindings for bindings with an internal state that requires that same instance to be used within a certain scope, for bindings that need synchronization, or for bindings that you have measured to be expensive to create.
기본적으로 scope 가 없어서 object 가 필요할때마다 생성해서 inject 해준다.
scope 를 통해 object 가 어느 boundary 에서 같이 쓰일지 결정하는데 해당 scope 가 살아 있는 동안 메모리에 올라가 있는 것이므로 잘 판단해서 쓰기 
생성에 load 가 많거나 특정 범위에서 같이 쓰여야 하는 경우 scope 를 지정하여 쓰기

