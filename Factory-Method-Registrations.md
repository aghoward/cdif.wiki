Sometimes you need to be able to create objects and dynamically specify arguments to their constructors. For this, cdif allows you to register and request `std::function` objects that specify arguments to constructors as well are return values. The syntax for this method is rather dense, but suffice it say that it is functionally equivalent to the below:

```cpp
template <typename TReturn, typename ... TArgs>
void RegisterFactory(const std::function<TReturn (TArgs...)> & resolver, const std::string & name = "");
```

The syntax above does not allow for a function taking no parameters, but in reality the `RegisterFactory` method will accept a function having any number of parameters. When a factory is registered, a copy of it will be returned for every request for that service. Note that the number of type parameters specified in `TArgs` must match the number of arguments passed to `resolver`. This is one of the few methods where you *must* explicitly specify all type parameters when registering the factory. It can be used like so:

```cpp
#include <functional>
#include <cdif/cdif.h>

int main() {
    auto container = cdif::Container();

    container.RegisterFactory<double, int, int>([] (int a, int b) { return (double)(a) / b; });

    auto divisionFactory = container.Resolve<std::function<double (int, int)>>();

    double half = divisionFactory(1, 2);

    return 0;
}
```