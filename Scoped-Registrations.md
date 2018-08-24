To this point all registrations have been talked about in the context of resolving one instance per dependency. Which means each time you invoke `cdif::Container::resolve<T>()` directly you get a new instance of `T`. This is also true for any of your types that accept `T` as a constructor parameter and have been resolved through the container. But what if that isn't the only use case you have? Enter the `cdif::RegistrationBuilder::in<Scope>()` method.

All calls to `cdif::Container::bind<...>()` return an instance of a `cdif::RegistrationBuilder`. Most of the time you won't need to concern yourself with the details of this class, you just need to know some of the methods on it for customizing your registrations. In this case, the `in<Scope>()` method accepts a template parameter of type `cdif::Scope` that allows you to specify when new instances of your class should be created. You have three options here:

1. `cdif::Scope::PerDependency` - This is the default and will create a new instance of your class, every time one is requested from the container using `cdif::Container::resolve`.
2. `cdif::Scope::PerThread` - This creates a single new instance for each thread that requests an instance from the container; but subsequent calls to `resolve` from the same thread will receive the same instance
3. `cdif::Scope::Singleton` - This creates a single instance that is returned for every call to `resolve` until the application ends.

Note that in order for the last two registrations to work, you have to adjust how you are resolving the registered class; because we can't hand out ten different copies of `T` which are all the same instance (those would be different copies that are different instances). When a type `T` is registered in either PerThread or Singleton scope, it can be resolved as `T&`, `T*`, or `std::shared_ptr<T>`. This helps ensure that all calls to `resolve` result in the same instance of the class being shared. Also note that you do not need to delete the `T*` returned from cdif in this case as it will be cleaned up automatically.

```
#include <cdif/cdif.h>

#include <cassert>

struct IFoo
{
    virtual void foo() const = 0;
};

struct Foo : public IFoo
{
    void foo() const override;
};

int main()
{
    auto container = cdif::Container();
    container.bind<Foo>().as<IFoo>().in<cdif::Scope::Singleton>().build();
    auto& a = container.resolve<IFoo&>();
    auto* b = container.resolve<IFoo*>();
    assert(&a == b);
}
```
