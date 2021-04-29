### Intérprete de Texto

La clase _Syntax_ es la encargada de llevar a cabo la interpretación del texto mediante el uso métodos privados que indetifican si en una línea de código se tiene una declaración,definición, print ó llamada de a método. Y a partir de la información obtenida se asigna un . A continuación se muestra la lista de métodos que dan soporte en dicha tarea.

*Ejemplo:



``


    class Syntax {

        private:
            bool fatal_error;
            void ignore_spaces(std::string* _text);    
            std::string identify_print(std::string* _text, TextView* _stdout);
            std::string identify_type(std::string* _string);
            std::string identify_label(std::string* _string);
            std::string identify_value(std::string* _text);
            std::string identify_instruction(std::string* _text, std::string type);
            std::string identify_operation(std::string* _text);
            std::string getSize(std::string _type);
            bool finisihed_sentence(std::string* _text);
            bool arytmethic(std::string _text);
            bool Only_1_Value(std::string _text);
            int calculate(std::string _variable_1, std::string _variable_2, std::string _operation);
        
        public:
            Syntax();
            void analyze(std::string text, TextView* _stdout_);
    }