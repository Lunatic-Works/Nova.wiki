# 存档升级
## 设计目标
- 在更新脚本的时候保持存档继续可用，目前如果更新脚本大部分情况会导致原存档没法用或者出现bug
- 避免引入额外存档或其他信息（如原脚本）
- 相同名字的node视为同一个node，不考虑逻辑上的bug：
  - 比如，某个存档的状态在新脚本中是存在但是不可能到达的，但是在旧脚本中是可能到达的，这种存档会被升级并保留
  - 如果一条已读的旧对话在一条新对话之后，那么在存档升级后，新对话会变成已读
  - 特别的，如果一个node在旧存档中已经读完并跳转到一个新的node，那么新node中的所有对话都会变成已读
  - 上述情况是因为存档的连续性，如果你已经经历过事件A，那么即使世界线发生变动，你逻辑上也应该经历过当前世界线事件A之前的所有事件
- 其他的限制：
  - 如果在已读对话中添加或修改了小游戏（或者移动了小游戏的位置），由于我们无法模拟小游戏的交互，目前整个存档升级会失败
- 用户需要根据脚本修改的情况自行判断存档升级是否会导致逻辑问题
  - 如果只是增加了新的分支和node，则不会有问题
  - 如果修改了已有node，比如加入了新对话，调换对话位置等，在大部分情况下不会有问题，只是新对话可能会变成已读的
  - 如果修改了node之间的逻辑关系，可能会导致逻辑bug
  - 如果在已有node中添加了小游戏等功能，则有较大的风险会导致存档无法升级

## 存档中增加的信息
- `GlobalSave`中增加了每个节点的hash值（`nodeHashes`），用来比较节点是否发生改变
- `ReachedDialogueData`中增加了该已读节点的hash值（`textHash`），用来比较对话是否相同
  - 该hash会同时考虑脚本和对话文本，并且只考虑默认语言
  - 由于我们不存储原脚本，并且存档升级只需要考虑将目前已读部分的存档转换成新的脚本，所以只需要添加这个信息就可以进行存档升级

## `Differ`
- 这个类是用来比较新旧node不同的对话，效果类似`diff`或`git diff`，最终输出结果包括：
  - 新旧node的距离（`distance`），即最少需要增/删多少次才能使旧node变为新node
  - 需要增/删的对话编号（`inserts`表示新增对话在新node中的编号，`deletes`表示删除对话在旧node中的编号）
  - 新node中的每一条对话在旧node中的编号（`remap`，-1表示这是新增的对话）
  - 旧node中的每一条对话在新node中编号的lowerBound（`leftMap`）和upperBound（`rightMap`），即其上一条（包括自己）和下一条（包括自己）未被删除的旧对话在新node中的编号
- 算法参考：Eugene W. Myers, An O(ND) diff algorithm, http://www.xmailserver.org/diff2.pdf
  - 事实上只有`leftMap`和`rightMap`是最终用到的信息，但先计算上述结果实现起来比较方便，并且这些部分复杂度只有`O(N)`相比核心部分可以忽略
  - 计算`distance`（以及数组`V`）是算法的核心，具体见参考资料，最坏复杂度是`O(ND)`，但期望复杂度是`O(N+D^2)`，其中N是两个node的长度和，D是`distance`
  - 本质上来说这个算法和LCS（最长公共子序列）原理是类似的，但是LCS的复杂度是`O(N^2)`
  - 由于旧node并不一定包括所有的对话（因为有可能这个node只读了一部分），并且在不引入其他信息的情况下也不知道旧node一共有多少对话，因此我们对参考算法进行了修改，相当于是在匹配旧node和新node的一个前缀。上述`distance`，`inserts`和`deletes`都是这个含义下定义的，而`remap`包含了整个新node，尾部新增的对话都map到-1；`leftMap`和`rightMap`在这个含义下定义不发生改变，不过由于`distance`定义不同，增/删的方式会不一样，因此结果不同

## 升级`ReachedData`
- 新增了一种`IReachedData`：`NodeUpgradeMaker`，用来表示某个node经历过升级，如果有多次升级则会有多条这样的记录
- `ReachedEndData`不考虑，因为在新存档中即使有已被删除的end，也不会有任何影响，并且我们不考虑逻辑上的bug
- 由于存档的设计，旧的`ReachedDialogueData`无法删除，而是插入一条`NodeUpgradeMaker`记录
- 当读到一条`NodeUpgradeMaker`记录时，会忽略这条记录之前所有对应node的`ReachedDialogueData`
- 新的`ReachedDialogueData`会在升级`Checkpoint`的时候自动加入（见下文）

## 升级`NodeRecord`
- 基本思路：从每个`NodeRecord`的开头出发运行一遍整个`NodeRecord`作为升级过后的`NodeRecord`
- 升级过后的`NodeRecord`会作为新的记录加在整个`Checkpoint`链表的末尾
  - 对于旧的`NodeRecord`，我们会更新所有其他`NodeRecord`中的引用以及`Bookmark`，以确保旧的存档不会被读取
- 首先需要确定的是：一个`NodeRecord`覆盖的区间在新脚本中的区间，这个可以根据Differ得到
  - 目前对于一个node被分割成多个`NodeRecord`的情况还没有很好的处理，还在完善中
- 其次，在目前的实现中，`NodeRecord`的第一个`Checkpoint`会被恢复，然后运行脚本来得到其他的`Checkpoint`
  - 这是由于我们假定前端组件的状态不应该跨node，同时variables已经被`NodeRecord`记录
  - 这对于一个node被分割成多个`NodeRecord`的情况也不是很好，需要完善
- 如果一个`NodeRecord`需要删除，有两种情况：
  - 这个node在新脚本中不存在了，这种情况我们会删除整个子树，因为没有其他信息将这个节点的孩子连接到其他节点上
  - 这个`NodeRecord`作为某个node的一部分在新脚本中不存在了，这种情况我们必须要求：或者这个节点没有兄弟，或者这个节点只有一个孩子，否则也无法将这个节点的孩子连接到其他节点上；这种情况只有可能发生小游戏中，会直接抛出异常

## 升级过程
- 遍历新的node，对hash发生变化的node运行Differ并记录结果
- 遍历旧的node，记录需要删除的node
- 对所有发生改变的node，插入`NodeUpgradeMaker`记录
- 遍历所有`NodeRecord`，升级
- 修改`Bookmark`中的`offset`和`dialogueIndex`，`dialogueIndex`的对应关系可以通过`Differ`得到

## WIP
- 处理一个node被分割成多个`NodeRecord`的情况
  - 尤其是小游戏
- 处理前端组件本身发生变化的情况，在这种情况下即使脚本不发生变化，某个组件在旧存档中会找不到恢复数据，因此需要一个默认值（可以采用initialCheckpoint的值）
  - 不考虑前端组件发生变化然后重名的情况，请避免
- 目前的Differ算法会产生一个不是很合适的结果，可能有改进的空间
