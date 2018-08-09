1. import the view

```kotlin
import one.oktw.galaxy.gui.view.GridGUIView
```

2. declare the layout and size and the field type to store data

```kotlin
        // we want to store this type of data
        private enum class Action {
            CREATE_OVERWORLD,
            CREATE_NETHER
        }
        
        // slot name we want to use
        private enum class Slot {
            NULL,
            CREATE_OVERWORLD,
            CREATE_NETHER
        }

        // layout in left to right, top to down format
        private val layout = asList(
            Slot.NULL,
            Slot.CREATE_OVERWORLD,
            Slot.NULL,
            Slot.CREATE_NETHER,
            Slot.NULL
        )
        
        // we ant to use hopper later, so it is 5 * 1
        private val dimension = Pair(5, 1)
```

3. create the view

```kotlin
    // make a hopper inventory
    override val inventory: Inventory = Inventory.builder()
        .of(InventoryArchetypes.HOPPER)
        .property(InventoryTitle.of(Text.of("Create galaxy")))
        .listener(InteractInventoryEvent::class.java, this::eventProcess)
        .build(main)

    // create the view with slot name and data type we want to store from the inventory
    private val view = GridGUIView<Slot, Action>(inventory, layout, dimension)
```

4. set item

```kotlin
        Button(ButtonType.PLANET_O).createItemStack()
            .apply {
                // must have some unique uuid
                offer(DataUUID(UUID.randomUUID()))
                offer(Keys.DISPLAY_NAME, Text.of(TextColors.GREEN, TextStyles.BOLD, "overworld"))
            }
            .let { 
                // set item on the Slot.CREATE_OVERWORLD with data Action.CREATE_OVERWORLD
                view.setSlot(Slot.CREATE_OVERWORLD, it, Action.CREATE_OVERWORLD) 
            }
```

5. get the data or field name

```kotlin
        // get the data from event
        val data: Action = view.getDataOf(event)
        // get the name and index in view of the itemStackSnapshotin event
        val (name, index) = view.getNameOf(event)

        // get the data from itemStackSnapshot
        val data: Action = view.getDataOf(event.cursorTransaction.default.orElse(null))
        // get the name and index in view  of the itemStackSnapshot
        val (name, index) = view.getNameOf(event.cursorTransaction.default.orElse(null))

        // get the data from itemStack
        val data: Action = view.getDataOf(event.cursorTransaction.default.orElse(null)?.createStack())
        // get the name and index in view of the itemStack
        val (name, index) = view.getNameOf(event.cursorTransaction.default.orElse(null)?.createStack())

        // get information about the event, like if it will affect the view, or it will only affect user backpack
        val detail = view.getDetail(event)
```