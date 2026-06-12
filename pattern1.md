## 第 1 章：欢迎来到设计模式世界——策略模式

### 1\.核心故事：模拟鸭子应用

你主管公司的一款超火的“模拟鸭子”游戏。一开始，系统里只有各种会呱呱叫（Quack）和游泳（Swim）的鸭子。因为大家都是鸭子，初版设计很简单：弄一个公共基类 Duck，让绿头鸭（MallardDuck）、红头鸭（RedheadDuck）去继承它。

危机来了： 主管突然要求：“让鸭子飞起来（Fly）。”

你一想，在基类 Duck 里面加个 fly() 方法，所有子类不就自动会飞了吗？

结果用户投诉：“为什么我屏幕上的橡皮鸭（Rubber Duck）在天上飞？” 原来，橡皮鸭继承 Duck 后，也自动继承了 fly()。

**错误的解决方案**

- **在子类中覆盖（Override）方法**： 把橡皮鸭的 fly() 覆写成“什么都不做”。如果以后加入“诱饵鸭”（木头做的，既不会飞也不会叫），又要覆写 fly() 和 quack()，这会导致大量重复的空代码。

- **利用接口（Interface）**： 把 Flyable 和 Quackable 抽成接口。会飞的鸭子才实现 Flyable。但是接口没有任何实现代码，这意味着如果有 50 种鸭子飞行动作一模一样，你必须在 50 个类里各自复制粘贴一遍相同的飞行代码。代码完全无法复用！

### 2\.Head First 的三大设计守则（OO Principles）

为了解决这个问题，本书提出了最核心的软件设计原则：

- 设计原则 1： 找出应用中可能需要变化之处，把它们独立出来，不要和那些不需要变化的代码混在一起。（封装变化）

- 设计原则 2： 针对接口编程，而不是针对实现编程。

- 设计原则 3： 多用组合（Composition），少用继承（Inheritance）。

### 3\.完美解法：策略模式（Strategy Pattern）

既然“飞行行为”和“叫声行为”在不断变化，我们就把它们从 Duck 类中抽离出来，分别做成两组独立的“行为类族”。

- 飞行行为接口： FlyBehavior

  - 实现类 A：FlyWithWings（用翅膀飞，真正的鸭子）

  - 实现类 B：FlyNoWay（不会飞，橡皮鸭）

- 叫声行为接口： QuackBehavior

  - 实现类 A：Quack（真的呱呱叫）

  - 实现类 B：Squeak（橡皮鸭吱吱叫）

  - 实现类 C：MuteQuack（不会叫）

在 Duck 类中，我们不再硬编码飞行和叫声，而是放两个接口变量：

    Java
    public abstract class Duck {
        // 组合行为接口
        FlyBehavior flyBehavior;
        QuackBehavior quackBehavior;

        public void performFly() {
            flyBehavior.fly(); // 委托给行为类去执行
        }
        
        public void performQuack() {
            quackBehavior.quack();
        }
        
        // 动态改变行为的关键！
        public void setFlyBehavior(FlyBehavior fb) {
            this.flyBehavior = fb;
        }
    }

## 归纳总结

### 1\. 什么是策略模式？

策略模式（Strategy Pattern）定义了算法族，分别封装起来，让它们之间可以互相替换。此模式让算法的变化独立于使用算法的客户。

### 2\. 模式结构组件

环境上下文（Context）： 维护一个对策略对象的引用（对应故事中的 Duck）。

抽象策略（Strategy）： 这是一个定义了所有支持算法的公共接口（对应 FlyBehavior）。

具体策略（Concrete Strategy）： 实现了具体算法的类（对应 FlyWithWings、FlyNoWay）。

### 3\. 它的最大痛点解决了什么？

避免了使用继承导致的子类代码膨胀和不具备特定能力的子类被迫继承错误行为的问题。

避免了写出大片的 if-else 或 switch-case 语句。

实现了运行时动态改变行为（比如：鸭子本来不会飞，吃了道具后，通过 setFlyBehavior 瞬间变得会飞了）。

### 4\. 什么时候用它？

当你发现一个系统里有许多类，它们之间的区别仅在于它们的行为/算法不同。

当你需要在一个固定流程中，动态地替换掉某一步骤的具体实现（如：不同的支付策略、不同的排序算法、不同的文件压缩格式）。