PerunDrawer - это плагин для Unity, который облегчает работу с инспектором и списками в нем.

Стандартный инспектор скрипта:

![Default unity list](https://github.com/ZblCoder/PerunDrawer/blob/wiki/wiki/Main_DefaultList.png)

Отображение инспектора с плагином PerunDrawer:
* Перетаскивать элементов списка при помощи DragAndDrop внутри списка или между разными списками;
* Добавление нового элемента одним кликом;
* Настройка выводи при помощи одних атрибутов, без написания отдельных классов;
* Поддержка перечислений с битовой маской и отображением в виде переключающихся кнопок;

![Perun list](https://github.com/ZblCoder/PerunDrawer/blob/wiki/wiki/Main_PerunList.png)

```csharp
public class PerunDraverDemo : MonoBehaviour
{
    [Flags]
    public enum EnumFlagsType 
    {
        None = 0,
        A = 1 << 1,
        B = 1 << 2,
        C = 1 << 3,
        All = A | B | C
    }
    [Serializable]
    public class Item
    {
        public string Name;
        [Range(0f, 1f)]
        public float Value;
        [EnumButtons]
        public EnumFlagsType Flags;
    }
    public List<Item> ItemList;
}
```
