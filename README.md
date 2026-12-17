# 🏨 Hotel Reservas

[![Testes](https://github.com/RaphaLima38/hotel-reservas2/actions/workflows/testes.yml/badge.svg)](https://github.com/RaphaLima38/hotel-reservas2/actions/workflows/testes.yml)
![Python](https://img.shields.io/badge/Python-3-1F1A15?style=flat-square&logo=python&logoColor=F5A524)
![POO](https://img.shields.io/badge/POO-heran%C3%A7a%20%C2%B7%20encapsulamento%20%C2%B7%20composi%C3%A7%C3%A3o-1F1A15?style=flat-square)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-s%C3%B3%20biblioteca%20padr%C3%A3o-1F1A15?style=flat-square)

Sistema de reservas de hotel em Python, no terminal, feito para praticar **programação orientada a objetos**: herança, encapsulamento, composição e listas como estrutura de dados. Projeto 03 da disciplina de POO (CEUB).

## Demonstração

```text
Opção> 1   Número do quarto: 101   Tipo do quarto: Luxo
Quarto 101 criado.
Opção> 2   ID do hóspede: 1   Nome: Ana Souza   Email: ana@email.com
Hóspede Ana Souza cadastrado.
Opção> 3   ID do hóspede: 1   Número do quarto: 101
Reserva feita: Ana Souza → Quarto 101
Opção> 3   ID do hóspede: 2   Número do quarto: 101
Erro ao reservar: Conflito: quarto ocupado
Opção> 5
Ana Souza → Quarto 101
```

## O que o sistema faz

Um menu no terminal permite:

1. Cadastrar quartos (número e tipo)
2. Cadastrar hóspedes (ID, nome e e-mail)
3. Fazer reservas, recusando quarto já ocupado
4. Cancelar reservas, liberando o quarto
5. Listar as reservas ativas

Todas as entradas numéricas são validadas antes do uso, e as mensagens de erro dizem o que corrigir.

## Modelo de classes

```mermaid
classDiagram
    Pessoa <|-- Hospede
    Pessoa <|-- Funcionario
    Hotel "1" o-- "*" Quarto
    Hotel "1" o-- "*" Hospede
    Hotel "1" o-- "*" Reserva
    Reserva --> Hospede
    Reserva --> Quarto
    class Pessoa {
      -_id: int
      -_nome: str
      -_email: str
      +get_id() int
      +get_nome() str
      +get_email() str
    }
    class Hospede {
      -_reservas: list
      +consultar_reservas() list
    }
    class Funcionario {
      +add_quarto(hotel, quarto)
      +registrar_hospede(hotel, hospede)
      +cancelar_reserva(hotel, reserva)
    }
    class Quarto {
      -_numero: int
      -_tipo: str
      -_disponivel: bool
      +reservar()
      +liberar()
      +esta_disponivel() bool
    }
    class Reserva {
      +hospede: Hospede
      +quarto: Quarto
    }
    class Hotel {
      -_quartos: list
      -_hospedes: list
      -_reservas: list
      +fazer_reserva(hospede, quarto) Reserva
      +cancelar_reserva(reserva)
    }
```

| Conceito de POO | Onde aparece |
|:--|:--|
| Herança | `Hospede` e `Funcionario` herdam de `Pessoa` |
| Encapsulamento | Atributos com `_` e acesso por `get_id()`, `get_nome()` e `get_email()` |
| Composição | `Reserva` liga um `Hospede` a um `Quarto` |
| Regras de negócio | `Quarto.reservar()` lança erro se o quarto já estiver ocupado |
| Estrutura de dados | `Hotel` guarda quartos, hóspedes e reservas em listas |

## Como executar

Só precisa de Python 3, sem bibliotecas externas.

```bash
git clone https://github.com/RaphaLima38/hotel-reservas2.git
cd hotel-reservas2
python main.py
```

## Testes

Os testes usam pytest e rodam automaticamente no GitHub Actions a cada push.

```bash
pip install -r requirements.txt
pytest -v
```

## Estrutura do projeto

```text
hotel-reservas2/
├── main.py            Menu no terminal e fluxo do sistema
├── models.py          Classes Pessoa, Hospede, Funcionario, Quarto, Reserva e Hotel
├── requirements.txt   pytest (só para os testes)
└── tests/
    ├── conftest.py
    └── test_models.py
```

---

Feito por [Raphael Victor](https://github.com/RaphaLima38), estudante de Análise e Desenvolvimento de Sistemas no CEUB.
