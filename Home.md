1. Introdução (Home)
Descrição do Sistema
O sistema de auto atendimento desenvolvido tem como objetivo oferecer uma experiência de compra online simples e eficiente. O sistema permite que os usuários adicionem produtos ao carrinho, visualizem os itens selecionados, atualizem as quantidades, removam itens e finalizem a compra. A estrutura foi projetada para ser integrada a um banco de dados, permitindo o armazenamento das informações de produtos, usuários e compras realizadas.

Motivação para o Desenvolvimento
A motivação para o desenvolvimento desse software surgiu a partir da minha experiência ao começar a vender doces na faculdade. Durante esse período, percebi que, embora houvesse demanda pelos meus produtos, sentia falta de uma solução que pudesse ajudar nas vendas quando eu estivesse ausente da lanchonete, como no caso de eventos ou períodos em que não poderia estar fisicamente no ponto de venda. Com isso, tive a ideia de criar um sistema que automatizasse o processo de pedidos, facilitando a compra online e melhorando a gestão do meu negócio, sem precisar de presença constante.

2. Padrões de Projeto
O sistema utiliza os seguintes padrões de projeto:

Singleton
Objetivo: Garantir que uma classe tenha apenas uma instância e fornecer um ponto de acesso global a ela.

Uso no Sistema: O padrão Singleton foi utilizado na classe Database, responsável pela conexão com o banco de dados. Com isso, garantimos que a conexão com o banco de dados seja única e reutilizada durante o ciclo de vida da aplicação.

`class Database {`
    `private static $instance;`
    `private $conn;`

    `private function __construct() {`
        `// Configurações da conexão`
    `}`

    `public static function getInstance() {`
        `if (self::$instance == null) {`
            `self::$instance = new Database();`
        `}`
        `return self::$instance;`
    `}`

    `public function connect() {`
        `return $this->conn;`
    `}`
`}`

Factory
Objetivo: Criar objetos sem expor a lógica de criação ao cliente.

Uso no Sistema: O padrão Factory foi utilizado para criar objetos de produtos. Através da ProductFactory, conseguimos gerar instâncias de produtos com características diferentes, facilitando a manutenção e a extensibilidade do código.

Snippet de Código: 

`class ProductFactory {`
    `public static function create($type) {`
        `if ($type == 'regular') {`
            `return new RegularProduct();`
        `} elseif ($type == 'discounted') {`
            `return new DiscountedProduct();`
        `}`
    `}`
`}`

3. Princípios de Projeto
Princípio da Responsabilidade Única (SRP)
Objetivo: Cada classe deve ter uma única responsabilidade e não ser sobrecarregada com múltiplas funções.

Uso no Sistema: A classe CarrinhoController tem a responsabilidade de gerenciar o carrinho de compras, enquanto a classe Database é responsável apenas pela conexão ao banco de dados. Isso facilita a manutenção do código e a expansão de funcionalidades.

Snippet de Código:

`class CarrinhoController {`
    `private $db;`

    `public function __construct(Database $db) {`
        `$this->db = $db;`
    `}`

    `// Funções específicas para o carrinho`
`}`

Princípio da Inversão de Dependência (DIP)
Objetivo: Classes de alto nível não devem depender de classes de baixo nível. Ambas devem depender de abstrações.

Uso no Sistema: A CarrinhoController depende de uma abstração de banco de dados, e não de uma implementação específica. Isso possibilita a troca do banco de dados no futuro sem impactar diretamente no funcionamento do sistema.

Snippet de Código:
`interface DatabaseInterface {`
    `public function connect();`
`}`

`class MySQLDatabase implements DatabaseInterface {`
    `public function connect() {`
        `// Conexão com MySQL`
    `}`
`}`

`class CarrinhoController {`
    `private $db;`

    `public function __construct(DatabaseInterface $db) {`
        `$this->db = $db;`
    `}`
`}`

4. Framework (Opcional)
Framework Utilizado
Optamos por não utilizar um framework específico para o desenvolvimento deste sistema, já que ele foi desenvolvido de forma simples, com foco em aprendizado de padrões de projeto e princípios de design. No entanto, se fosse necessário escalar o projeto no futuro, frameworks como Laravel (para PHP) ou Symfony poderiam ser adotados para facilitar a construção de sistemas mais complexos e robustos.

Por que a escolha foi não usar um framework?
A escolha de não utilizar um framework foi feita para que o foco estivesse na compreensão dos padrões de projeto e na construção de um sistema sem a abstração de um framework pesado. Isso também permitiu maior flexibilidade na estruturação do código.

5. Conclusão
Lições Aprendidas
Este projeto nos ensinou a importância de seguir boas práticas de design de software, como a aplicação de padrões de projeto e princípios de programação. Trabalhar com o padrão Singleton e o princípio da responsabilidade única nos ajudou a organizar o código de maneira mais eficiente e escalável.

Dificuldades Encontradas
Uma das maiores dificuldades foi implementar a integração do carrinho com o banco de dados de maneira eficiente e garantir a persistência correta dos dados durante a finalização da compra. Além disso, a aplicação de alguns princípios de design em um código inicial foi desafiadora, mas nos ajudou a criar um código mais limpo e fácil de manter.

Livia de Oliveira Fernandes
