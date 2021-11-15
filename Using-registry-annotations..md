Since forge introduced `DeferredRegistry`s modders have been advised to use it. However, in our opinion it is very inconvenient requiring `#get`s everywhere. And such, we introduced registry annotations.
## `@RegistryHolder`
For a registry annotation to work, the class in which it exists **has** to be annotated with `@RegistryHolder(value = modid)`. Note: <strong>if you do not specify the mod id, it will be defaulted to our mod id (`machina`). A mod should not register anything on others' mods ids.</strong>
## `@Register<Object>`
Ok, so now that our registry class has the `@RegistryHolder` annotation, let's register some stuff. Most objects that have a `DeferredRegister` have an equivalent in the form of an annotation:
* Item -> `@RegisterItem(value = registry_name)`
* Block -> `@RegisterBlock(value = registry_name)`
* BlockItem -> `@RegisterBlockItem` (As you might have seen, there is no registry name field in this annotation. This is due to the fact that the item will have the same registry name as the block.)
* ContainerType<?> -> `@RegisterContainerType(value = registry_name)`
* TileEntityType<?> -> `@RegisterTileEntityType(value = registry_name)`
* ParticleType<?> -> `@RegisterParticleType(value = registry_name)`
* Effect -> `@RegisterEffect(value = registry_name)`
* PlanetTrait -> `@RegisterPlanetTrait(id = registry_name)` (Please not that because `PlanetTrait`s are our new registry, we encourage using this method on top of a `DeferredRegister`)
<strong>Please not that in all of the examples above, `registry_name` should be the path of the object's registry name. The namespace (mod id) depends on the mod id specified in the `@RegistryHolder` annotation.</sctrong> <br>
Ok. Let's try to convert a traditional (`DefferedRegister`) way of handling registries into our way.
```java
public final class DefferedRegisterExample {
    public static final DeferredRegister<Object> OBJECTS = DeferredRegister.create(object_registry, "modid");

    public static final RegistryObject<Object> TEST = OBJECTS.register(registry_name, Object::new); // A reference would be `compareObj == TEST.get()`

    public static void register(IEventBus modBus) {
        OBJECTS.register(modBus);
    }
}

@RegistryHolder("mod_id")
public final class AnnotationsExample {
    @RegisterObject(registry_name)
    public static final Object TEST = new Object(); // A reference would be `compareObj == TEST`
}
```
As you might have seen, our way is less of a struggle.

## Exception
At this moment we <strong>do not</strong> have registry annotations for fluids due to them being registered in a weird order. Here we use a `DeferredRegister<Fluid>` because we can use suppliers with it. (note: we might add `Supplier`s support for registry annotations at one point) 

