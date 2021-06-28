## Lista doblemente enlazada

Se utilizó para almacenar con las direcciones de memoria de cada DiskNodo de la memoria luego de haber sido leído desde los parámetros del .XML

```
class ListDiskNode {

private:

    DiskNode* head;
    int size = 1;

public:

    ListDiskNode();
    void Add(std::string path);
    void DeleteNode(int i);

};

class DiskNode {

private:

    std::string path;
    ListPath *data = new ListPath();
    DiskNode* back;
    DiskNode* next;

public:

    DiskNode(std::string path);
    DiskNode* GetNext();
    DiskNode* GetBack();
    void SetBack(DiskNode* node);
    void SetNext(DiskNode* node);
    ListPath* GetData();
    void FillPath();

};

```

## Lista Enlazada

Se utilizó para almacenar la dirección de cada archivo .txt desde de los disk nodos, para el uso de escritura y lectura de los datos.

```
class ListPath {

private:

    NodePath* head;
    int size;

public:

    ListPath();
    void AddFinal(std::string name, std::string path);

};

class NodePath {

private:

    std::string name;
    std::string path;

    NodePath* next;

public:

    NodePath(std::string name, std::string path);
    NodePath* GetNext();
    void SetNext(NodePath* node);

};


```

## Vector <data type>

Se utilizó para el almacenamiento de los chars y los bitset<8> a la hora de la conversión de string a bytes y viceversa.
