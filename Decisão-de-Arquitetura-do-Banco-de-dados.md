O PostgreSQL foi selecionado como banco de dados para o sistema de controle de pedidos da lanchonete devido à sua robustez e à capacidade de atender de forma eficiente às necessidades de um problema essencialmente relacional. A estrutura dos dados envolvidos – clientes, pedidos, produtos e categorias – exige um banco de dados que garanta integridade e desempenho ao lidar com relacionamentos complexos.

1. Modelo Relacional

* O PostgreSQL é um banco de dados relacional completo, capaz de lidar com relações complexas, como:

* Associação de pedidos a clientes identificados ou não.
* Relacionamento de produtos com categorias fixas e combinações personalizadas de itens (por exemplo, lanche, acompanhamento e bebida).
* Histórico de pedidos vinculados a informações de progresso e status (Recebido, Em preparação, Pronto, Finalizado).
* A integridade referencial, garantida por chaves primárias e estrangeiras, assegura que os relacionamentos entre essas entidades sejam consistentes e confiáveis.
* Integridade transacional ACID, garantindo que as operações em múltiplas tabelas (como criação de pedidos e atualizações de status) sejam realizadas com consistência.


## Documentação do Banco de Dados

Este documento descreve a estrutura do banco de dados utilizado no projeto. Inclui a descrição de cada tabela, suas colunas e os relacionamentos entre elas.

### Tabelas de Usuário

#### `user`

| Coluna       | Tipo       | Detalhes                        |
| ------------ | ---------- | ------------------------------- |
| `id`         | `int`      | Chave primária, auto-incremento |
| `name`       | `string`   | Nome do usuário                 |
| `document`   | `string`   | Documento de identidade         |
| `password`   | `string`   | Senha do usuário                |
| `created_at` | `datetime` | Data de criação                 |
| `updated_at` | `datetime` | Data de atualização             |
| `deleted_at` | `datetime` | Data de exclusão (soft delete)  |

#### `role`

| Coluna       | Tipo       | Detalhes                        |
| ------------ | ---------- | ------------------------------- |
| `id`         | `int`      | Chave primária, auto-incremento |
| `name`       | `string`   | Nome da função                  |
| `created_at` | `datetime` | Data de criação                 |
| `updated_at` | `datetime` | Data de atualização             |
| `deleted_at` | `datetime` | Data de exclusão (soft delete)  |

#### `user_role`

| Coluna       | Tipo       | Detalhes                       |
| ------------ | ---------- | ------------------------------ |
| `user_id`    | `int`      | Chave estrangeira para `user`  |
| `role_id`    | `int`      | Chave estrangeira para `role`  |
| `created_at` | `datetime` | Data de criação                |
| `updated_at` | `datetime` | Data de atualização            |
| `deleted_at` | `datetime` | Data de exclusão (soft delete) |

### Tabelas de Pedido

#### `order`

| Coluna           | Tipo       | Detalhes                                                                     |
| ---------------- | ---------- | ---------------------------------------------------------------------------- |
| `id`             | `int`      | Chave primária, auto-incremento                                              |
| `total_price`    | `double`   | Preço total do pedido                                                        |
| `user_id`        | `int`      | Chave estrangeira para `user`                                                |
| `payment_status` | `enum`     | Status de pagamento (`pending`, `approved`, `canceled`)                      |
| `order_status`   | `enum`     | Status do pedido (`none`, `received`, `in_preparation`, `ready`, `finished`) |
| `created_at`     | `datetime` | Data de criação                                                              |
| `updated_at`     | `datetime` | Data de atualização                                                          |

#### `product_order`

| Coluna       | Tipo       | Detalhes                         |
| ------------ | ---------- | -------------------------------- |
| `id`         | `int`      | Chave primária, auto-incremento  |
| `product_id` | `int`      | Chave estrangeira para `product` |
| `quantity`   | `int`      | Quantidade do produto            |
| `order_id`   | `int`      | Chave estrangeira para `order`   |
| `created_at` | `datetime` | Data de criação                  |

### Tabelas de Produto

#### `product`

| Coluna        | Tipo       | Detalhes                          |
| ------------- | ---------- | --------------------------------- |
| `id`          | `int`      | Chave primária, auto-incremento   |
| `name`        | `string`   | Nome do produto                   |
| `description` | `string`   | Descrição do produto              |
| `price`       | `numeric`  | Preço do produto                  |
| `figure_url`  | `string`   | URL da imagem do produto          |
| `enabled`     | `bool`     | Se o produto está ativado         |
| `category_id` | `int`      | Chave estrangeira para `category` |
| `created_at`  | `datetime` | Data de criação                   |
| `updated_at`  | `datetime` | Data de atualização               |
| `deleted_at`  | `datetime` | Data de exclusão (soft delete)    |

#### `category`

| Coluna       | Tipo       | Detalhes                        |
| ------------ | ---------- | ------------------------------- |
| `id`         | `int`      | Chave primária, auto-incremento |
| `name`       | `string`   | Nome da categoria               |
| `created_at` | `datetime` | Data de criação                 |
| `updated_at` | `datetime` | Data de atualização             |
| `deleted_at` | `datetime` | Data de exclusão (soft delete)  |

### Diagrama do Banco de Dados

O diagrama abaixo ilustra a estrutura das tabelas e suas relações:

```mermaid
erDiagram
    user {
        int id PK
        string name
        string document
        string password
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    role {
        int id PK
        string name
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    user_role {
        int user_id FK
        int role_id FK
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    order {
        int id PK
        double total_price
        int user_id FK
        payment_status payment_status_type
        order_status order_status_type
        datetime created_at
        datetime updated_at
    }

    product_order {
        int id PK
        int product_id FK
        int order_id FK
        int quantity
        datetime created_at
    }

    product {
        int id PK
        string name
        string description
        numeric price
        string figure_url
        bool enabled
        int category_id FK
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    category {
        int id PK
        string name
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    user_role ||--o{ user : "belongs to"
    user_role ||--o{ role : "has"
    order ||--o{ user : "placed by"
    product_order ||--o{ product : "includes"
    product_order ||--o{ order : "in"
    product ||--o{ category : "belongs to"
```

### Detalhes Adicionais

- **Chave Primária (PK)**: Identificador único de cada registro na tabela.
- **Chave Estrangeira (FK)**: Referência a registros em outras tabelas.
- **Soft Delete**: Colunas `deleted_at` usadas para implementar exclusão lógica.