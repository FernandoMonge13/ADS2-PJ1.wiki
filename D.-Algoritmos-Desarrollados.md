### Intérprete de Texto

La clase _Syntax_ es la encargada de llevar a cabo la interpretación del texto mediante el uso de métodos que indetifican si en una línea de código se tiene una declaración,definición, print ó llamada de a método. Y a partir de la información obtenida se asigna un tipo de _instruction_ que sirve para identificar el protocolo que se debe llevar a cabo con ese conjunto de datos en específico. A continuación se muestra la lista de métodos que dan soporte en dicha tarea.

    class Syntax {

        private:
            int calculate(std::string _variable_1, std::string _variable_2, std::string _operation);
            std::string identify_instruction(std::string* _text, std::string type);
            std::string identify_print(std::string* _text, TextView* _stdout);
            std::string identify_operation(std::string* _text);
            std::string identify_label(std::string* _string);
            std::string identify_type(std::string* _string);
            std::string identify_value(std::string* _text);
            std::string getSize(std::string _type);
            void ignore_spaces(std::string* _text);
            bool finisihed_sentence(std::string* _text);
            bool Only_1_Value(std::string _text);
            bool arytmethic(std::string _text);
            bool fatal_error;
                
        public:
            void analyze(std::string text, TextView* _stdout_);
            Syntax();
    }


Ahora bien, el método de _analyze_, es el que ejecuta de forma organizada los métodos anteriores dentro de un ciclo _while_ en el que con cada ejecución se realiza la lectura de una línea de código, además de validar diferentes errores de sintaxis. El ciclo _while_ se ejecuta hasta que se haya recorrido todo el texto o se encuentre un error de sintaxis que activará el flag de _fatal_error_. A continuación se muestra un segmento del ciclo

    void Syntax::analyze(std::string text, TextView* _stdout_) {
    
        fatal_error = false;
        std::string instruction;
        std::string to_print;
        std::string label;
        std::string value;
        std::string type;
        std::cout << "" << std::endl;
        std::cout << "Proceso de interpretación:" << std::endl;
        while (!text.empty() && !fatal_error){
            // print case
            to_print = identify_print(&text, _stdout_);
            if (to_print != "error") {
                if (to_print != "printed") {
                    std::cout << "operacion: " + to_print << std::endl;
                    //arytmethic(to_print);
                }
            }
            else {
                type = identify_type(&text);
                label = identify_label(&text);
                instruction = identify_instruction(&text, type);
    
                if (instruction != "declaration" && !fatal_error) {
                    if (Only_1_Value(text)) {
                        value = identify_value(&text);
                        // verificar type y value compatibles
                    }
                    else{
                        value = identify_operation(&text);
                    }
                    std::cout << "value = " + value << std::endl;
                }
                client.construction(type, label, value, instruction,instruction, this->getSize(type));
                client.start();
            }
    
        }
        if (fatal_error){
            spdlog::error("Fatal Error: canceled analisys ");
            //std::cout << "Fatal Error: the interpret process have to stop" << std::endl;
        }
        std::cout << "----------------" << std::endl;
    }