Registering an implementation of an interface (pure-virtual class) works nearly the same as registrations for concrete classes: call `bind<TImplementation, TCtorArgs...>()` filling in `TImplementation` with the concrete class and `TArgs...` with it's constructor arguments, then call `as<TInterface>()` on the resulting object. It's that easy. Note that `TImplementation` must derive `TInterface` for this to work, or else you'll get a compile error.


```
#include <cdif/cdif.h>

#include <memory>

struct IFoo
{
    virtual void Foo() const = 0;
};

struct Foo
{
    void Foo() const override {}
};

int main()
{
    auto container = cdif::Container();
    container.bind<Foo>().as<IFoo>().build();
    auto foo = container.resolve<std::unique_ptr<IFoo>>();
}
```

Note that when calling `resolve` we asked for a pointer to `IFoo` instead of `Foo`. This allows you to easily keep the knowledge of your exact implementations separate from the consumers who only know the interface. Further, note that we asked for a `std::unique_ptr` to the interface. Obviously we can't instantiate an instance of the interface directly, so we can't make a call to `cdif::Container::resolve<IFoo>()`, but we can ask for a pointer type to `IFoo`. When you make an interface registration using `bind<TConcrete>().as<TInterface>()` you get registrations for the following types: `TConcrete`, `TInterface*`, `std::shared_ptr<TInterface>`, and `std::unique_ptr<TInterface>`. This means that you can ask the container to resolve any of those and it will just work.