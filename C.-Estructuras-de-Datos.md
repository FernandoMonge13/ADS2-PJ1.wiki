***
### Lista Simplemente Enlazada 
En este caso cada nodo tiene un único enlace al siguiente nodo de la lista, esto a diferencia de una lista doblemente enlazada donde esta cuanta con una conexión hacia el nodo anterior y al siguiente, cabe aclarar que el último elemento de la lista siempre apuntará a nulo, en nuestro caso este tipo de lista fue implementada para saber que posición en memoria ocupa una variable N a partir de la cabeza del bloque de memoria. En un extracto del código se puede ver el proceso de inserción y eliminación.

* Ejemplo:


``


    int List::insert(std::string N, std::string name, std::string type, std::string _size) {


        temporal =  new Node;
        temporal->setName(name);
        temporal->setN(stoi(N));
        temporal->setType(type);


        if (flag){
            head = temporal;
            tail = temporal;
            temporal->setNext(nullptr);
            flag = false;
            return tail->getN();
        }else{
            tail->setNext(temporal);
            tail = temporal;
            return tail->getN();
        }
    }

    void List::remove(std::string name) {

        temporal = head;
        Node* prev;

        while (temporal->getNext() != nullptr && temporal->getName() != name){

            prev = temporal;
            temporal = temporal->getNext();
        }
        if (temporal->getName() == name){
            prev->setNext(temporal->getNext());
            delete temporal;
        }else if (temporal->getNext() == nullptr){

        }

    }