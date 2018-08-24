All these registrations are great and all, but where should I put them? I recommend using registration modules. These are small classes that implement `cdif::IModule` (also available from the `cdif/cdif.h` header) and set up all the registrations for a container. This will help you keep your code base clean and focused on the task at hand, and move all the type creation logic off to its own little corner.

The `cdif::IModule` interface is extremely simple:

```cpp
class IModule {
    public:
        virtual void load(cdif::Container &) = 0;
};
```

To implement it, simply derive from the `IModule` interface and implement the `load` function. All your registrations should be performed inside the module after calling `load`. The container also provides a simple method that allows creating and loading your modules all in one step:

```cpp
template <typename TModule>
void registerModule();
```

This method of the `cdif::Container` class will call your module's default constructor, and then call load passing itself as the only parameter to `Load`. After this call, any objects registered with the container inside the module will be available for resolution using `cdif::Container::resolve`.