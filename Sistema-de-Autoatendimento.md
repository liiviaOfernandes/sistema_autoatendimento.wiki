### Relatório Final: Sistema de Autoatendimento para Vendas de Doces

---

#### **1. Introdução (Home)**

##### **Descrição do Sistema**
O sistema de autoatendimento desenvolvido busca proporcionar uma experiência de compra online simplificada e eficiente, direcionada para vendas de doces e sobremesas. Ele permite aos usuários:

- Adicionar produtos ao carrinho de compras.
- Visualizar os itens selecionados.
- Atualizar quantidades de produtos.
- Remover itens do carrinho.
- Finalizar a compra.

A estrutura do sistema foi planejada para ser integrada a um banco de dados, armazenando informações sobre produtos, usuários e transações. 

##### **Motivação para o Desenvolvimento**
A ideia para o sistema surgiu a partir de experiências pessoais no gerenciamento de vendas de doces na faculdade. Identifiquei a necessidade de automatizar pedidos para momentos em que não pudesse estar presente fisicamente no ponto de venda, como eventos ou horários de aula. Assim, este projeto foi concebido como uma solução prática para melhorar a gestão e facilitar o acesso dos clientes aos produtos.

---

#### **2. Padrões de Projeto**

##### **2.1 Singleton**
- **Objetivo:** Garantir que uma classe tenha apenas uma instância e fornecer um ponto de acesso global.
- **Uso no Sistema:** Utilizado na classe `Database` para gerenciar a conexão com o banco de dados, assegurando uma única instância de conexão.

**Exemplo de Código:**
```php
class Database {
    private static $instance;
    private $conn;

    private function __construct() {
        // Configurações da conexão
    }

    public static function getInstance() {
        if (self::$instance == null) {
            self::$instance = new Database();
        }
        return self::$instance;
    }

    public function connect() {
        return $this->conn;
    }
}
```

---

##### **2.2 Factory**
- **Objetivo:** Criar objetos sem expor a lógica de criação ao cliente.
- **Uso no Sistema:** Implementado para gerar instâncias de produtos com diferentes características, como produtos regulares e promocionais.

**Exemplo de Código:**
```php
class ProductFactory {
    public static function create($type) {
        if ($type == 'regular') {
            return new RegularProduct();
        } elseif ($type == 'discounted') {
            return new DiscountedProduct();
        }
    }
}
```

---

#### **3. Princípios de Projeto**

##### **3.1 Princípio da Responsabilidade Única (SRP)**
- **Objetivo:** Cada classe deve ter uma única responsabilidade.
- **Uso no Sistema:** A classe `CarrinhoController` gerencia apenas o carrinho de compras, enquanto a classe `Database` é dedicada à conexão com o banco de dados.

**Exemplo de Código:**
```php
class CarrinhoController {
    private $db;

    public function __construct(Database $db) {
        $this->db = $db;
    }

    // Funções específicas para o carrinho
}
```

---

##### **3.2 Princípio da Inversão de Dependência (DIP)**
- **Objetivo:** As classes de alto nível devem depender de abstrações, e não de implementações concretas.
- **Uso no Sistema:** A classe `CarrinhoController` depende de uma interface de banco de dados, permitindo flexibilidade para mudanças futuras.

**Exemplo de Código:**
```php
interface DatabaseInterface {
    public function connect();
}

class MySQLDatabase implements DatabaseInterface {
    public function connect() {
        // Conexão com MySQL
    }
}

class CarrinhoController {
    private $db;

    public function __construct(DatabaseInterface $db) {
        $this->db = $db;
    }
}
```

---

#### **4. Framework**

##### **Framework Utilizado**
Neste projeto, não foi utilizado nenhum framework específico. A escolha foi feita para priorizar o aprendizado de conceitos fundamentais de orientação a objetos, padrões de projeto e princípios de design.

##### **Possibilidades Futuras**
Para escalar o sistema, frameworks como Laravel ou Symfony poderiam ser considerados, oferecendo maior estruturação e funcionalidades integradas, como gerenciamento de rotas e controle de dependências.

---

#### **5. Conclusão**

##### **Lições Aprendidas**
Este projeto foi essencial para reforçar boas práticas de design de software, incluindo a aplicação de padrões e princípios. O aprendizado sobre organização de código e modularidade será valioso para projetos futuros.

##### **Dificuldades Encontradas**
A integração entre o carrinho de compras e o banco de dados foi um desafio, especialmente para garantir persistência e consistência nos dados. Além disso, aplicar princípios como DIP em um projeto pequeno exigiu esforço para reestruturar o código adequadamente.

---

#### **6. Autora**
**Lívia de Oliveira Fernandes**  
Curso: Bacharelado em Sistemas de Informação  
Disciplina: Programação Orientada a Objetos 2 – 2024/1  
Professora: Fabíola S. F. Pereira  

---

Se precisar de ajustes ou mais detalhes, é só avisar! 😊