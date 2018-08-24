Suppose you have an interface with multiple implementations, and you want to use all those implementations inside a composite object. Registering a list of your interface objects would be tedious without a builtin method to help out. This is where `cdif::Container::buildList()` comes to the rescue. It allows you to use your pre-existing registrations to also tell the container "sometime in the future, I may need a list of all these". So let's see how it works:

```
#include <cdif/cdif.h>

#include <memory>
#include <vector>

struct Foo { ... };

struct IFooRepository
{
    virtual void Add(const Foo&) = 0;
};

struct MsSqlFooRepository : public IFooRepository
{
    void Add(const Foo&) override;
};

struct Neo4jFooRepository : public IFooRepository
{
    void Add(const Foo&) override;
};

struct FooRepositoryComposite : public IFooRepository
{
private:
    std::vector<std::unique_ptr<IFooRepository>> _implementations;

public:
    FooRepositoryComposite(std::vector<std::unique_ptr<IFooRepository>> implementations)
        : _implementations(implementations) {}
};


int main()
{
    auto container = cdif::Container();
    container.bind<MsSqlFooRepository>().as<IFooRepository>().named("SQLFoo").build();
    container.bind<Neo4jFooRepository>().as<IFooRepository>().named("GraphFoo").build();
    container.bind<FooRepositoryComposite>().as<IFooRepository>().build();

    container.bindList<std::unique_ptr<IFooRepository>,
        std::unique_ptr<MsSqlFooRepository>,
        std::unique_ptr<Neo4jFooRepository>>()
        .build();

    auto repository = container.resolve<FooRepositoryComposite>();

    return 0;
}
```

In this instance, the constructor for the composite accepts a `std::vector` of `std::unique_ptr`s. Note that `std::unique_ptr<IFooRepository>` could have been replaced with `std::shared_ptr<IFooRepository>` or `IFooRepository*` since all of these can be contained a list of pure-virtual classes. Also note that `std::vector` could have just as easily been `std::list` or `std::array`. The `bindList` function has the same rules as `bind` in that it still returns a `cdif::ContainerBuilder` and you can call all the same methods on it (`in`, `named`, etc) and you still have to call `build` when you're done.