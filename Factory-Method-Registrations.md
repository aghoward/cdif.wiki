Sometimes you need to be able to create objects and dynamically specify arguments to their constructors. For this, cdif allows you to register and request `std::function` objects that specify arguments to constructors as well as return values. The syntax for this method is the same as for concrete registrations, except `bind` also accepts a function object as a parameter:

```cpp
template <typename TReturn, typename ... TArgs>
RegistrationBuilder bind(const std::function<TReturn (TArgs...)>& resolver);
```

The only difference between this method and the `bind` method for concrete classes, is that this one accepts a function as a parameter. The function passed into the method will be the one that is returned for a call to `resolve<std::function<TReturn (TArgs...)>>`. As with the other `RegistrationBuilder` classes, it is important to call `build()` when you are done with it or else your registration will be lost.

```cpp
#include <functional>
#include <cdif/cdif.h>

int main() {
    auto container = cdif::Container();

    container.bind<double, int, int>([] (int a, int b) { return (double)(a) / b; })
        .build();

    auto divisionFactory = container.resolve<std::function<double (int, int)>>();

    double half = divisionFactory(1, 2);

    return 0;
}
```