## 常用DS
#### Array
```c#
//一维数组
//声明
type[] arrayName；
//初始化
type[] Arr = new type[length];//必须填length
array = new type[]{};//空数组 没法用 没任何意义
array = new type[]{1,2,4,4,};//最后多个逗号没事
//使用
//在使用中直接通过索引使用 初始化时确定的数组长度就已经固定 后续不能更改
array.Length//.Length属性获取数组长度
//二维数组 每一行的列数相同
type[,] ar = new type[2,2];
type[,] ar = new type[,]{};//空数组 没法用 没任何意义
type[,] ar = new type[,]{{2,2},{1,1}};
ar.GetLength();//获取数组行数
ar[index].GetLength();//获取数组某行的列数
//交错数组
//交错数组 每一行的列数不同
type[][] xarr;
xarr.Length//.Length获取行数
xarr[index].Length//获取某行列数
```
#### List<T>
```c#
//非泛型List类型不安全 存在装箱拆箱问题不用
// 1. 构造函数
List<T> list = new List<T>();                  // 空列表
List<T> list = new List<T>{};
List<T> list = new List<T>(int capacity);      // 指定初始容量
List<T> list = new List<T>(IEnumerable[] collection);    // 从其他集合初始化
List<T> list = new List<T> { item1, item2 };   // 集合初始化器

// 2. 属性
int count = list.Count;        // 元素数量
int capacity = list.Capacity;  // 容量（可手动设置：list.Capacity = 100;）
T this[int index] = list[0];   // 索引访问器（读/写）

// 3. 添加元素
list.Add(T item);              // 添加单个元素
list.AddRange(IEnumerable<T>); // 添加集合元素

// 4. 插入元素
list.Insert(int index, T item);               // 在指定位置插入
list.InsertRange(int index, IEnumerable<T>);  // 插入集合

// 5. 删除元素
list.Remove(T item);           // 删除第一个匹配元素（返回bool）
list.RemoveAt(int index);      // 删除指定索引元素
list.RemoveRange(int index, int count); // 删除指定范围
list.Clear();                  // 清空所有元素

// 6. 查找元素
int index = list.IndexOf(T item);          // 查找第一个匹配元素的索引
int index = list.LastIndexOf(T item);      // 查找最后一个匹配元素的索引
bool exists = list.Contains(T item);       // 判断是否包含元素
T find = list.Find(Predicate<T> match);    // 查找第一个匹配条件的元素
List<T> finds = list.FindAll(Predicate<T> match); // 查找所有匹配元素

// 7. 排序与反转
list.Sort();                   // 排序（需T实现IComparable<T>）
list.Sort(Comparison<T>);      // 自定义比较器排序
list.Reverse();                // 反转元素顺序

// 8. 其他常用
List<T> sub = list.GetRange(int index, int count); // 获取子列表
void CopyTo(T[] array);        // 复制到数组
void CopyTo(int index, T[] array, int arrayIndex, int count); // 部分复制
```
#### LinkedList<T>
```C#
// 1. 构造函数
LinkedList<T> linkedList = new LinkedList<T>();                  // 空链表
LinkedList<T> linkedList = new LinkedList<T>(IEnumerable<T>);    // 从其他集合初始化

// 2. 属性
int count = linkedList.Count;                          // 元素数量
LinkedListNode<T> first = linkedList.First;            // 首节点
LinkedListNode<T> last = linkedList.Last;              // 尾节点
bool isEmpty = linkedList.Count == 0;                  // 判断是否为空

// 3. 添加元素
linkedList.AddFirst(T item);                           // 在头部添加元素
linkedList.AddFirst(LinkedListNode<T> node);           // 在头部添加节点
linkedList.AddLast(T item);                            // 在尾部添加元素
linkedList.AddLast(LinkedListNode<T> node);            // 在尾部添加节点

// 4. 插入元素（基于节点的前后插入）
linkedList.AddBefore(LinkedListNode<T> node, T item);  // 在指定节点前插入元素
linkedList.AddBefore(LinkedListNode<T> node, LinkedListNode<T> newNode); // 插入节点
linkedList.AddAfter(LinkedListNode<T> node, T item);   // 在指定节点后插入元素
linkedList.AddAfter(LinkedListNode<T> node, LinkedListNode<T> newNode);  // 插入节点

// 5. 删除元素
bool removed = linkedList.Remove(T item);              // 删除第一个匹配元素（返回是否成功）
linkedList.Remove(LinkedListNode<T> node);             // 删除指定节点
linkedList.RemoveFirst();                              // 删除首节点
linkedList.RemoveLast();                               // 删除尾节点
linkedList.Clear();                                    // 清空所有元素

// 6. 查找元素
LinkedListNode<T> node = linkedList.Find(T item);      // 查找第一个匹配元素的节点
LinkedListNode<T> lastNode = linkedList.FindLast(T item); // 查找最后一个匹配元素的节点
bool contains = linkedList.Contains(T item);           // 判断是否包含元素

// 7. 节点操作（通过节点获取前后元素）
T value = node.Value;                                  // 获取节点值
LinkedListNode<T> prev = node.Previous;                // 获取前一个节点
LinkedListNode<T> next = node.Next;                    // 获取后一个节点
//LinkedListNode
// 1. 节点创建
LinkedListNode<T> node = new LinkedListNode<T>(T value); // 手动创建节点（需添加到链表才有效）
LinkedListNode<T> node = linkedList.AddLast(T value);    // 添加元素时自动创建并返回节点

// 2. 节点核心属性
T value = node.Value;                  // 获取/设置节点存储的值
LinkedListNode<T> prevNode = node.Previous; // 获取前一个节点（null表示无）
LinkedListNode<T> nextNode = node.Next;     // 获取后一个节点（null表示无）
LinkedList<T> ownerList = node.List;        // 获取节点所属的链表（null表示已脱离链表）

// 3. 节点状态判断
bool isInList = node.List != null;     // 节点是否属于某个链表
bool isFirstNode = linkedList.First == node; // 是否为首节点
bool isLastNode = linkedList.Last == node;   // 是否为尾节点

// 4. 节点操作（结合链表）
linkedList.AddBefore(node, newNode);   // 在当前节点前插入新节点
linkedList.AddAfter(node, newNode);    // 在当前节点后插入新节点
linkedList.Remove(node);               // 从链表中移除当前节点
```
#### Stack<T>
```c#
// 1. 构造函数
Stack<T> stack = new Stack<T>();                  // 空栈
Stack<T> stack = new Stack<T>(int capacity);      // 指定初始容量
Stack<T> stack = new Stack<T>(IEnumerable<T>);    // 从其他集合初始化

// 2. 属性
int count = stack.Count;                          // 元素数量
bool isEmpty = stack.Count == 0;                  // 判断是否为空

// 3. 入栈操作
stack.Push(T item);                               // 将元素压入栈顶

// 4. 出栈与访问操作
T topItem = stack.Peek();                         // 获取栈顶元素（不删除）
T poppedItem = stack.Pop();                       // 移除并返回栈顶元素（栈空时抛异常）

// 5. 查找与包含
bool contains = stack.Contains(T item);           // 判断是否包含指定元素

// 6. 清除与复制
stack.Clear();                                    // 清空所有元素
T[] array = stack.ToArray();                      // 转换为数组（顺序：栈顶→栈底）
void CopyTo(T[] array, int index);                // 复制到数组（从指定索引开始）

// 7. 遍历（从栈顶到栈底）
foreach (T item in stack)
{
    // 遍历顺序与入栈顺序相反（后进先出）
}
```
#### Queue<T>
```csharp
// 1. 构造函数
Queue<T> queue = new Queue<T>();                  // 空队列
Queue<T> queue = new Queue<T>(int capacity);      // 指定初始容量
Queue<T> queue = new Queue<T>(IEnumerable<T>);    // 从其他集合初始化

// 2. 属性
int count = queue.Count;                          // 元素数量
bool isEmpty = queue.Count == 0;                  // 判断是否为空

// 3. 入队操作
queue.Enqueue(T item);                            // 将元素加入队尾

// 4. 出队与访问操作
T frontItem = queue.Peek();                       // 获取队首元素（不删除）
T dequeuedItem = queue.Dequeue();                 // 移除并返回队首元素（队空时抛异常）

// 5. 查找与包含
bool contains = queue.Contains(T item);           // 判断是否包含指定元素

// 6. 清除与复制
queue.Clear();                                    // 清空所有元素
T[] array = queue.ToArray();                      // 转换为数组（顺序：队首→队尾）
void CopyTo(T[] array, int index);                // 复制到数组（从指定索引开始）

// 7. 遍历（从队首到队尾）
foreach (T item in queue)
{
    // 遍历顺序与入队顺序一致（先进先出）
}
```
#### HashTable<T>
```csharp
//Dictionary
// 1. 构造函数
Dictionary<TKey, TValue> dict = new Dictionary<TKey, TValue>();                  // 空字典
Dictionary<TKey, TValue> dict = new Dictionary<TKey, TValue>(int capacity);      // 指定初始容量
Dictionary<TKey, TValue> dict = new Dictionary<TKey, TValue>(IEqualityComparer<TKey> comparer); // 自定义键比较器
Dictionary<TKey, TValue> dict = new Dictionary<TKey, TValue>(IEnumerable<KeyValuePair<TKey, TValue>>); // 从其他键值对集合初始化

// 2. 属性
int count = dict.Count;                                      // 键值对数量
bool isEmpty = dict.Count == 0;                              // 判断是否为空
ICollection<TKey> keys = dict.Keys;                          // 所有键的集合（不可修改）
ICollection<TValue> values = dict.Values;                    // 所有值的集合（不可修改）
IEqualityComparer<TKey> comparer = dict.Comparer;            // 获取键的比较器

// 3. 添加键值对
dict.Add(TKey key, TValue value);                            // 添加（键已存在则抛异常）
dict[key] = value;                                           // 添加或覆盖（键存在则更新值）

// 4. 访问与获取
bool hasValue = dict.TryGetValue(TKey key, out TValue value); // 安全获取值（存在返回true）
TValue value = dict[key];                                    // 直接获取（键不存在则抛异常）

// 5. 查找判断
bool containsKey = dict.ContainsKey(TKey key);                // 判断是否包含指定键
bool containsValue = dict.ContainsValue(TValue value);        // 判断是否包含指定值

// 6. 删除操作
bool removed = dict.Remove(TKey key);                         // 删除指定键的键值对（成功返回true）
dict.Clear();                                                // 清空所有键值对

// 7. 遍历
foreach (KeyValuePair<TKey, TValue> pair in dict)
{
    TKey key = pair.Key;      // 键
    TValue value = pair.Value; // 值
}

// 遍历键
foreach (TKey key in dict.Keys) { ... }

// 遍历值
foreach (TValue value in dict.Values) { ... }

// 8. 其他操作
dict.Clear();                                                // 清空字典
Dictionary<TKey, TValue> newDict = new Dictionary<TKey, TValue>(dict); // 复制字典
//HashSet
// 1. 构造函数
HashSet<T> hashSet = new HashSet<T>();                  // 空哈希集合
HashSet<T> hashSet = new HashSet<T>(IEnumerable<T>);    // 从其他集合初始化（自动去重）
HashSet<T> hashSet = new HashSet<T>(IEqualityComparer<T> comparer); // 自定义相等比较器

// 2. 属性
int count = hashSet.Count;                              // 元素数量
bool isEmpty = hashSet.Count == 0;                      // 判断是否为空
IEqualityComparer<T> comparer = hashSet.Comparer;       // 获取使用的相等比较器

// 3. 添加元素
bool added = hashSet.Add(T item);                       // 添加元素（成功返回true，已存在返回false，自动去重）
hashSet.UnionWith(IEnumerable<T> other);                // 添加另一集合的所有元素（自动去重）

// 4. 删除元素
bool removed = hashSet.Remove(T item);                  // 删除指定元素（存在返回true，否则false）
int removedCount = hashSet.RemoveWhere(Predicate<T> match); // 删除所有满足条件的元素，返回删除数量
hashSet.Clear();                                        // 清空所有元素

// 5. 查找与判断
bool contains = hashSet.Contains(T item);               // 判断是否包含指定元素（O(1)时间复杂度）
bool isSubset = hashSet.IsSubsetOf(IEnumerable<T> other); // 判断是否为另一集合的子集
bool isSuperset = hashSet.IsSupersetOf(IEnumerable<T> other); // 判断是否为另一集合的超集
bool hasOverlap = hashSet.Overlaps(IEnumerable<T> other); // 判断与另一集合是否有交集
bool setEquals = hashSet.SetEquals(IEnumerable<T> other); // 判断与另一集合是否包含完全相同的元素

// 6. 集合运算（修改原集合）
hashSet.IntersectWith(IEnumerable<T> other);            // 保留与另一集合的交集
hashSet.ExceptWith(IEnumerable<T> other);               // 移除与另一集合的交集
hashSet.SymmetricExceptWith(IEnumerable<T> other);      // 保留仅在一个集合中存在的元素

// 7. 遍历（无固定顺序，因哈希存储特性）
foreach (T item in hashSet)
{
    // 遍历顺序不保证与添加顺序一致
}

// 8. 转换操作
T[] array = hashSet.ToArray();                          // 转换为数组
List<T> list = hashSet.ToList();                        // 转换为List<T>
```
#### BinaryTree
```csharp
/// <summary>
/// 二叉树的节点类，用于存储数据并维护左右子节点的引用
/// </summary>
/// <typeparam name="T">节点存储的数据类型</typeparam>
public class TreeNode<T>
{
    /// <summary>
    /// 节点中存储的实际数据
    /// </summary>
    public T Value { get; set; }         
    
    /// <summary>
    /// 指向当前节点的左子节点（左孩子）
    /// </summary>
    public TreeNode<T> Left { get; set; }  
    
    /// <summary>
    /// 指向当前节点的右子节点（右孩子）
    /// </summary>
    public TreeNode<T> Right { get; set; } 

    /// <summary>
    /// 构造函数：初始化节点值，默认左右子节点为null
    /// </summary>
    /// <param name="value">节点要存储的值</param>
    public TreeNode(T value)
    {
        Value = value;   // 赋值节点数据
        Left = null;     // 初始左子节点为空
        Right = null;    // 初始右子节点为空
    }
}
/// <summary>
/// 二叉树类，实现二叉树的基本操作（以二叉搜索树为例）
/// 二叉搜索树特性：左子树所有节点值 < 根节点值；右子树所有节点值 > 根节点值
/// </summary>
/// <typeparam name="T">树中存储的数据类型</typeparam>
public class BinaryTree<T>
{
    /// <summary>
    /// 树的根节点（整个树的入口点）
    /// </summary>
    public TreeNode<T> Root { get; private set; } 

    /// <summary>
    /// 构造函数：初始化空树（根节点为null）
    /// </summary>
    public BinaryTree()
    {
        Root = null;  // 空树的根节点为null
    }

    /// <summary>
    /// 向树中插入新值（公开方法）
    /// </summary>
    /// <param name="value">要插入的值</param>
    /// <param name="comparer">用于比较值大小的比较器（处理不同类型的比较逻辑）</param>
    public void Insert(T value, IComparer<T> comparer)
    {
        // 调用递归插入方法，更新根节点引用（可能插入到空树形成新根）
        Root = InsertRecursive(Root, value, comparer);
    }

    /// <summary>
    /// 递归插入节点的私有辅助方法
    /// </summary>
    /// <param name="node">当前递归处理的节点</param>
    /// <param name="value">要插入的值</param>
    /// <param name="comparer">值比较器</param>
    /// <returns>返回更新后的节点引用（用于维护树结构）</returns>
    private TreeNode<T> InsertRecursive(TreeNode<T> node, T value, IComparer<T> comparer)
    {
        // 递归终止条件：找到空位置，创建新节点并返回
        if (node == null)
        {
            return new TreeNode<T>(value);  // 新建节点存储当前值
        }

        // 比较要插入的值与当前节点值的大小
        int comparison = comparer.Compare(value, node.Value);

        if (comparison < 0)
        {
            // 插入值 < 当前节点值 → 递归插入到左子树
            node.Left = InsertRecursive(node.Left, value, comparer);
        }
        else if (comparison > 0)
        {
            // 插入值 > 当前节点值 → 递归插入到右子树
            node.Right = InsertRecursive(node.Right, value, comparer);
        }
        // 若comparison == 0（值相等），此处选择忽略重复值（可根据需求修改）

        // 返回当前节点（维持树结构不变）
        return node;
    }

    /// <summary>
    /// 检查树中是否包含指定值（公开方法）
    /// </summary>
    /// <param name="value">要查找的值</param>
    /// <param name="comparer">值比较器</param>
    /// <returns>存在返回true，否则返回false</returns>
    public bool Contains(T value, IComparer<T> comparer)
    {
        // 调用递归查找方法
        return ContainsRecursive(Root, value, comparer);
    }

    /// <summary>
    /// 递归查找节点的私有辅助方法
    /// </summary>
    /// <param name="node">当前递归处理的节点</param>
    /// <param name="value">要查找的值</param>
    /// <param name="comparer">值比较器</param>
    /// <returns>找到返回true，否则返回false</returns>
    private bool ContainsRecursive(TreeNode<T> node, T value, IComparer<T> comparer)
    {
        // 递归终止条件：节点为null → 未找到
        if (node == null)
            return false;

        // 比较查找值与当前节点值
        int comparison = comparer.Compare(value, node.Value);

        if (comparison == 0)
        {
            // 找到匹配值 → 返回true
            return true;
        }
        else if (comparison < 0)
        {
            // 查找值 < 当前节点值 → 递归查找左子树
            return ContainsRecursive(node.Left, value, comparer);
        }
        else
        {
            // 查找值 > 当前节点值 → 递归查找右子树
            return ContainsRecursive(node.Right, value, comparer);
        }
    }

    /// <summary>
    /// 前序遍历（公开方法）：根节点 → 左子树 → 右子树
    /// </summary>
    /// <param name="action">遍历到节点时执行的操作（如打印、处理值）</param>
    public void PreOrderTraversal(Action<T> action)
    {
        // 调用递归前序遍历方法
        PreOrderRecursive(Root, action);
    }

    /// <summary>
    /// 递归前序遍历的私有辅助方法
    /// </summary>
    private void PreOrderRecursive(TreeNode<T> node, Action<T> action)
    {
        // 若节点不为null，则执行遍历
        if (node != null)
        {
            action(node.Value);          // 1. 先处理当前根节点
            PreOrderRecursive(node.Left, action);  // 2. 再遍历左子树
            PreOrderRecursive(node.Right, action); // 3. 最后遍历右子树
        }
    }

    /// <summary>
    /// 中序遍历（公开方法）：左子树 → 根节点 → 右子树
    /// 对于二叉搜索树，中序遍历结果为升序排列
    /// </summary>
    public void InOrderTraversal(Action<T> action)
    {
        InOrderRecursive(Root, action);
    }

    /// <summary>
    /// 递归中序遍历的私有辅助方法
    /// </summary>
    private void InOrderRecursive(TreeNode<T> node, Action<T> action)
    {
        if (node != null)
        {
            InOrderRecursive(node.Left, action);   // 1. 先遍历左子树
            action(node.Value);          // 2. 再处理当前根节点
            InOrderRecursive(node.Right, action);  // 3. 最后遍历右子树
        }
    }

    /// <summary>
    /// 后序遍历（公开方法）：左子树 → 右子树 → 根节点
    /// </summary>
    public void PostOrderTraversal(Action<T> action)
    {
        PostOrderRecursive(Root, action);
    }

    /// <summary>
    /// 递归后序遍历的私有辅助方法
    /// </summary>
    private void PostOrderRecursive(TreeNode<T> node, Action<T> action)
    {
        if (node != null)
        {
            PostOrderRecursive(node.Left, action);  // 1. 先遍历左子树
            PostOrderRecursive(node.Right, action); // 2. 再遍历右子树
            action(node.Value);          // 3. 最后处理当前根节点
        }
    }
}
```
## LEETCODE
