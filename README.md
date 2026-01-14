## Opgaver 

#### Opgave 1

Implementer metoden `inorder(TreeNode<E> current)` i `BinarySearchTreeImpl` klassen. 
Den skal lave et gennemløb af træet og udskrive elementet af hver knude i inorder rækkefølge.

**Ekstra opgave**

Tilføj en ekstra parameter til `inorder(Consumer<TreeNode<E>> consumer)` metoden. Consumer 
er et funktionelt interface med metoden ``void accept(T t)``, så man kan kalde `inorder()` metoden 
med et lambda udtryk. 

Eksempel:

        binarySearchTree.inorder(t -> System.out.println(t.getElement() + " "));
        binarySearchTree.inorder(t -> t.setElement(t.getElement() + 10));
        binarySearchTree.inorder(t -> System.out.println(t.getElement() + " "));

---

#### Opgave 2

Implementer en ``preorder`` metoder der gennemløber alle knuderne i træet i preorder rækkefølge.

---

#### Opgave 3



