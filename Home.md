| Код | Результат |
| -- | -- |
| ``` Default unity list ``` | ![Default unity list](https://github.com/ZblCoder/PerunDrawer/blob/wiki/wiki/Main_DefaultList.png) |
| [PerunDemo] | ![Perun list](https://github.com/ZblCoder/PerunDrawer/blob/wiki/wiki/Main_PerunList.png) |

[PerunDemo]: 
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

