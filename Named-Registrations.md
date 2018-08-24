Sometimes you need more than one registration of the same type, maybe because in some instances you need to call the default constructor and in other instances you need to call a more complex constructor. Thus far, this scenario causes problems with how to make such a registration. Enter the `cdif::RegistrationBuilder::named(const std::string& name)` function. As you can see from the signature, it allows you to give arbitrary string names to your registrations. These can be used in conjunction with the `cdif::Container::resolve(const std::string& name)` function to retrieve an instance of the named registration. The example below illustrates its usage:

```
#include <cdif/cdif.h>

#include <cassert>
#include <functional>
#include <string>

int main()
{
    auto container = cdif::Container();
    container.register<int, int, int>([] (int lhs, int rhs) { return lhs + rhs; }).named("addition").build();
    container.register<int, int, int>([] (int lhs, int rhs) { return lhs - rhs; }).named("subtraction").build();
    container.register<int, int, int>([] (int lhs, int rhs) { return lhs * rhs; }).build();

    auto adder = container.resolve<std::function<int (int, int)>("addition");
    assert (adder(4, 2) == 6);

    auto subtracter = container.resolve<std::function<int (int, int)>("subtraction");
    assert (subtracter(4, 2) == 2);

    auto multiplier = container.resolve<std::function<int (int, int)>();
    assert (multiplier(4, 2) == 8);

    return 0;
}
```

As you can tell from the example, using named registrations allows you to have multiple registrations of the same type which can be looked up with a name. It also allows you to have a "default" implementation that is returned when there is no name provided to the `resolve` method. This feature goes hand-in-hand with the next feature...


## Dependency Parameter Customization

Sometimes you have a class that has two different dependencies of the same type that are expected to be different values. Named registrations allows you to register multiple different ways to create the same type, but it doesn't offer a solution for injecting those different registrations into your other classes. This is where the `cdif::RegistrationBuilder::withIndexedParameterFrom<size_t Index, typename TDependency>(std::function<TDependency (const cdif::Container&)> resolver)` function comes in. That's quite a long signature, so let's break it down.

First off, it has two template parameters: `Index` and `TDependency`. `Index` is of type `size_t` and specifies the zero-based index of the constructor's parameter list which you are trying to customize. This means that if the registration is bound like this: `container.bind<Foo, Bar, Baz, Qux>()`, then the type `Foo` has 3 constructor parameters typed `Bar`, `Baz`, and `Qux`. Which means we could specify either 0, 1, or 2 as `Index` when calling `withIndexedParameterFrom`. The second template parameter, `TDependency` can be deduced by the function passed in, but it should always be the same type as the one corresponding to the constructor parameter at index `Index`. This will make more sense later.

Lastly the function accepts a factory function with signature `std::function<TDependency (const cdif::Container&)>`. This function tells the container how to resolve the constructor's parameter (`TDependency`) at index `Index`. The function takes a single argument of type `cdif::Container` which allows you to reuse the container to look up other types you may need when building `TDependency`. Let's look at an example to make sense of all this:

```
#include <cdif/cdif.h>

#include <string>

class Foo
{
private:
    std::string _meow;
    std::string _bark;

public:
    Foo(std::string meow, std::string bark)
        : _meow(meow), _bark(bark) {}
};

int main()
{
    auto container = cdif::Container();
    container.bind<std::string>([] () { return "Meow!"; }).named("cat").build();
    container.bind<std::string>([] () { return "Woof!"; }).named("dog").build();
    container.bind<Foo, std::string, std::string>()
        .withIndexedParameterFrom<0>([] (const auto& ctx) { return ctx.resolve<std::string>("cat"); })
        .withIndexedParameterFrom<1>([] (const auto& ctx) { return ctx.resolve<std::string>("dog"); })
        .build();

    return 0;
}
```

In this example both of the constructor parameters were resolved using named registrations which helps in distinguishing which instance belongs to which parameter. Note that even though we specified all the constructor parameters using `withIndexedParameterFrom`, that doesn't need to be the case. In this instance, we needed to do so because all of our `std::string` registrations were named and there was not a default registrations; however we could have easily chosen one of the registration to be the default and only used `withIndexedParameterFrom` when we needed a non-default registration to fill in the dependency.