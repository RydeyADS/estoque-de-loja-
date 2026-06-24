Schema::create('produtos', function (Blueprint $table) {

             // Chave primária auto incremento
            $table->id();
            

            //Marca do produto
            $table->string('marca');


             // Nome da marca do produto
            $table->string('modelo');


            //Cor do produto
            $table->string('cor');


            //Memoria RAM
            $table->integer('memoria_ram')->default(8);


            //Quantidade de armazenamento do produto
            $table->integer('armazenamento');


            //Numero de reistro do aparelho
            $table->string('imei', 15);


            // Aparelho novo ou usado
            $table->string('estado');


             // Estoque
            // Começa com 0 por padrão
            $table->integer('estoque')->default(0);