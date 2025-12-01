yccrain的github库
from enum import Enum

# 颜色枚举类（更直观区分红黑节点）
class Color(Enum):
    RED = 0
    BLACK = 1

# 红黑树节点类
class RBNode:
    def __init__(self, key, color=Color.RED):
        self.key = key          # 节点关键字
        self.color = color      # 节点颜色（默认红色，符合插入规则）
        self.left = None        # 左子节点
        self.right = None       # 右子节点
        self.parent = None      # 父节点

# 红黑树类
class RBTree:
    def __init__(self):
        # 全局 NIL 哨兵节点（所有空叶子节点共享，颜色为黑色）
        self.NIL = RBNode(key=None, color=Color.BLACK)
        self.root = self.NIL    # 初始时树为空，根节点指向 NIL

    # ------------------------------ 旋转操作 ------------------------------
    def left_rotate(self, x):
        """左旋操作：以 x 为中心左旋，x 的右子节点 y 成为新的父节点"""
        y = x.right  # y 是 x 的右子节点
        x.right = y.left  # 将 y 的左子树（T2）挂载到 x 的右子树

        # 若 y 的左子树非 NIL，更新其父亲为 x
        if y.left != self.NIL:
            y.left.parent = x

        # 更新 y 的父亲（继承 x 的父亲）
        y.parent = x.parent
        if x.parent == self.NIL:  # x 是根节点，y 成为新根
            self.root = y
        elif x == x.parent.left:  # x 是左孩子，y 替代 x 成为左孩子
            x.parent.left = y
        else:  # x 是右孩子，y 替代 x 成为右孩子
            x.parent.right = y

        # x 成为 y 的左子节点
        y.left = x
        x.parent = y

    def right_rotate(self, y):
        """右旋操作：以 y 为中心右旋，y 的左子节点 x 成为新的父节点"""
        x = y.left  # x 是 y 的左子节点
        y.left = x.right  # 将 x 的右子树（T2）挂载到 y 的左子树

        # 若 x 的右子树非 NIL，更新其父亲为 y
        if x.right != self.NIL:
            x.right.parent = y

        # 更新 x 的父亲（继承 y 的父亲）
        x.parent = y.parent
        if y.parent == self.NIL:  # y 是根节点，x 成为新根
            self.root = x
        elif y == y.parent.left:  # y 是左孩子，x 替代 y 成为左孩子
            y.parent.left = x
        else:  # y 是右孩子，x 替代 y 成为右孩子
            y.parent.right = x

        # y 成为 x 的右子节点
        x.right = y
        y.parent = x

    # ------------------------------ 插入操作 ------------------------------
    def insert(self, key):
        """插入关键字 key，返回插入后的节点（若已存在则返回 None）"""
        # 1. 普通二叉查找树插入逻辑
        new_node = RBNode(key=key)
        parent = self.NIL  # 记录父节点
        current = self.root  # 从根节点开始查找插入位置

        while current != self.NIL:
            parent = current
            if new_node.key < current.key:
                current = current.left
            elif new_node.key > current.key:
                current = current.right
            else:
                # 关键字已存在，不重复插入
                print(f"关键字 {key} 已存在，无需重复插入")
                return None

        # 设置新节点的父节点
        new_node.parent = parent
        if parent == self.NIL:
            self.root = new_node  # 树为空，新节点成为根
        elif new_node.key < parent.key:
            parent.left = new_node
        else:
            parent.right = new_node

        # 初始化新节点的子节点为 NIL
        new_node.left = self.NIL
        new_node.right = self.NIL

        # 2. 插入后平衡调整（修复红黑树规则）
        self._insert_fixup(new_node)
        return new_node

    def _insert_fixup(self, z):
        """插入后的平衡修复：解决连续红色节点问题"""
        # 只要父节点是红色，就破坏了规则4（红色节点的子节点必须为黑色）
        while z.parent.color == Color.RED:
            # 情况1：父节点是祖父节点的左孩子
            if z.parent == z.parent.parent.left:
                uncle = z.parent.parent.right  # 叔父节点（祖父的右孩子）

                # 子情况1a：叔父节点为红色 → 仅需变色
                if uncle.color == Color.RED:
                    z.parent.color = Color.BLACK  # 父节点变黑
                    uncle.color = Color.BLACK     # 叔父节点变黑
                    z.parent.parent.color = Color.RED  # 祖父节点变红
                    z = z.parent.parent  # 向上传递，检查祖父节点
                # 子情况1b/c：叔父节点为黑色 → 需要旋转+变色
                else:
                    # 子情况1b：z 是父节点的右孩子 → 先左旋转换为1c
                    if z == z.parent.right:
                        z = z.parent
                        self.left_rotate(z)
                    # 子情况1c：z 是父节点的左孩子 → 右旋+变色
                    z.parent.color = Color.BLACK
                    z.parent.parent.color = Color.RED
                    self.right_rotate(z.parent.parent)
            # 情况2：父节点是祖父节点的右孩子（与情况1对称）
            else:
                uncle = z.parent.parent.left  # 叔父节点（祖父的左孩子）

                # 子情况2a：叔父节点为红色 → 仅需变色
                if uncle.color == Color.RED:
                    z.parent.color = Color.BLACK
                    uncle.color = Color.BLACK
                    z.parent.parent.color = Color.RED
                    z = z.parent.parent
                # 子情况2b/c：叔父节点为黑色 → 旋转+变色
                else:
                    # 子情况2b：z 是父节点的左孩子 → 先右旋转换为2c
                    if z == z.parent.left:
                        z = z.parent
                        self.right_rotate(z)
                    # 子情况2c：z 是父节点的右孩子 → 左旋+变色
                    z.parent.color = Color.BLACK
                    z.parent.parent.color = Color.RED
                    self.left_rotate(z.parent.parent)

        # 确保根节点始终为黑色（规则2）
        self.root.color = Color.BLACK

    # ------------------------------ 查找操作 ------------------------------
    def search(self, key):
        """查找关键字 key，返回节点（不存在返回 None）"""
        current = self.root
        while current != self.NIL:
            if key < current.key:
                current = current.left
            elif key > current.key:
                current = current.right
            else:
                return current  # 找到关键字，返回节点
        return None  # 未找到

    # ------------------------------ 删除操作 ------------------------------
    def delete(self, key):
        """删除关键字 key，成功返回 True，失败返回 False"""
        # 1. 查找要删除的节点
        z = self.search(key)
        if z is None or z == self.NIL:
            print(f"关键字 {key} 不存在，删除失败")
            return False

        # 2. 普通二叉查找树删除逻辑（找到替代节点）
        y = z  # 记录最终被删除的节点（或替代节点）
        original_color = y.color  # 记录被删除节点的原始颜色

        # 子情况1：z 左子树为空 → 用右子树替代
        if z.left == self.NIL:
            x = z.right  # x 是替代节点
            self._transplant(z, z.right)
        # 子情况2：z 右子树为空 → 用左子树替代
        elif z.right == self.NIL:
            x = z.left
            self._transplant(z, z.left)
        # 子情况3：z 左右子树都不为空 → 找后继节点替代
        else:
            y = self._minimum(z.right)  # z 的后继节点（右子树最小值）
            original_color = y.color
            x = y.right

            # 若后继节点是 z 的直接右孩子 → 直接替代
            if y.parent == z:
                x.parent = y
            else:
                # 先将后继节点的右子树替代后继节点
                self._transplant(y, y.right)
                y.right = z.right
                y.right.parent = y

            # 用后继节点替代 z
            self._transplant(z, y)
            y.left = z.left
            y.left.parent = y
            y.color = z.color  # 继承 z 的颜色

        # 3. 若被删除的是黑色节点 → 修复黑高不足问题
        if original_color == Color.BLACK:
            self._delete_fixup(x)

        # 释放被删除节点的内存（Python 会自动垃圾回收，此处仅作标记）
        del z
        return True

    def _transplant(self, u, v):
        """子树替换：用 v 子树替换 u 子树（保持二叉查找树特性）"""
        if u.parent == self.NIL:
            self.root = v
        elif u == u.parent.left:
            u.parent.left = v
        else:
            u.parent.right = v
        v.parent = u.parent

    def _minimum(self, node):
        """查找以 node 为根的子树中的最小值节点（后继节点查找用）"""
        while node.left != self.NIL:
            node = node.left
        return node

    def _delete_fixup(self, x):
        """删除后的平衡修复：解决黑高不足问题"""
        # 只要 x 不是根且为黑色，就存在黑高不足
        while x != self.root and x.color == Color.BLACK:
            # 情况1：x 是父节点的左孩子
            if x == x.parent.left:
                sibling = x.parent.right  # 兄弟节点（父的右孩子）

                # 子情况1a：兄弟节点为红色 → 先变色+左旋，转换为兄弟为黑色的情况
                if sibling.color == Color.RED:
                    sibling.color = Color.BLACK
                    x.parent.color = Color.RED
                    self.left_rotate(x.parent)
                    sibling = x.parent.right

                # 子情况1b：兄弟的两个子节点都是黑色 → 兄弟变红，x 向上传递
                if sibling.left.color == Color.BLACK and sibling.right.color == Color.BLACK:
                    sibling.color = Color.RED
                    x = x.parent
                # 子情况1c/d：兄弟的子节点至少一个红色 → 旋转+变色
                else:
                    # 子情况1c：兄弟的右子节点为黑色 → 先右旋转换为1d
                    if sibling.right.color == Color.BLACK:
                        sibling.left.color = Color.BLACK
                        sibling.color = Color.RED
                        self.right_rotate(sibling)
                        sibling = x.parent.right
                    # 子情况1d：兄弟的右子节点为红色 → 左旋+变色
                    sibling.color = x.parent.color
                    x.parent.color = Color.BLACK
                    sibling.right.color = Color.BLACK
                    self.left_rotate(x.parent)
                    x = self.root  # 修复完成，退出循环
            # 情况2：x 是父节点的右孩子（与情况1对称）
            else:
                sibling = x.parent.left  # 兄弟节点（父的左孩子）

                # 子情况2a：兄弟节点为红色 → 变色+右旋
                if sibling.color == Color.RED:
                    sibling.color = Color.BLACK
                    x.parent.color = Color.RED
                    self.right_rotate(x.parent)
                    sibling = x.parent.left

                # 子情况2b：兄弟的两个子节点都是黑色 → 兄弟变红
                if sibling.right.color == Color.BLACK and sibling.left.color == Color.BLACK:
                    sibling.color = Color.RED
                    x = x.parent
                # 子情况2c/d：兄弟的子节点至少一个红色 → 旋转+变色
                else:
                    # 子情况2c：兄弟的左子节点为黑色 → 先左旋转换为2d
                    if sibling.left.color == Color.BLACK:
                        sibling.right.color = Color.BLACK
                        sibling.color = Color.RED
                        self.left_rotate(sibling)
                        sibling = x.parent.left
                    # 子情况2d：兄弟的左子节点为红色 → 右旋+变色
                    sibling.color = x.parent.color
                    x.parent.color = Color.BLACK
                    sibling.left.color = Color.BLACK
                    self.right_rotate(x.parent)
                    x = self.root  # 修复完成，退出循环

        # 确保 x 为黑色（恢复黑高）
        x.color = Color.BLACK

    # ------------------------------ 辅助操作：遍历与打印 ------------------------------
    def inorder_traversal(self, node=None):
        """中序遍历（递归）：验证二叉查找树的有序性，返回 (key, color) 列表"""
        result = []
        if node is None:
            node = self.root
        def _traverse(current):
            if current != self.NIL:
                _traverse(current.left)
                color_str = "RED" if current.color == Color.RED else "BLACK"
                result.append((current.key, color_str))
                _traverse(current.right)
        _traverse(node)
        return result

    def print_tree(self):
        """打印红黑树的中序遍历结果（直观查看节点和颜色）"""
        traversal = self.inorder_traversal()
        print("红黑树中序遍历（key: color）：", end="")
        for key, color in traversal:
            print(f" {key}:{color}", end="")
        print("\n")


# ------------------------------ 测试代码 ------------------------------
if __name__ == "__main__":
    # 初始化红黑树
    rbt = RBTree()

    # 测试插入操作
    insert_keys = [10, 20, 30, 15, 25, 5, 35]
    print("=== 测试插入操作 ===")
    for key in insert_keys:
        rbt.insert(key)
        print(f"插入 {key} 后：", end="")
        rbt.print_tree()

    # 测试查找操作
    print("=== 测试查找操作 ===")
    search_key = 15
    found_node = rbt.search(search_key)
    if found_node:
        color_str = "RED" if found_node.color == Color.RED else "BLACK"
        print(f"找到关键字 {search_key}，颜色：{color_str}\n")
    else:
        print(f"未找到关键字 {search_key}\n")

    # 测试删除操作
    print("=== 测试删除操作 ===")
    delete_key = 20
    rbt.delete(delete_key)
    print(f"删除 {delete_key} 后：", end="")
    rbt.print_tree()

    # 测试删除不存在的关键字
    rbt.delete(100)
