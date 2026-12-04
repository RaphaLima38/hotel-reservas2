# Hotel Reservas

Sistema de reservas de hotel em Python, feito no terminal, para praticar **programação orientada a objetos**: herança, encapsulamento, composição e listas como estrutura de dados. Entrega do projeto 03.

O código está no arquivo [`Raphael_lima_projeto03.zip`](Raphael_lima_projeto03.zip), no formato em que foi entregue.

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

Requer Python 3.10 ou mais recente.

```bash
git clone https://github.com/RaphaLima38/hotel-reservas2.git
cd hotel-reservas2
# extraia Raphael_lima_projeto03.zip e entre na pasta do projeto
cd hotel-reservas
python -m venv .venv
.venv\Scripts\activate        # Windows (no Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
python main.py
```

## Testes

Os testes ficam em `tests/` e usam pytest:

```bash
pip install pytest
pytest
```

## Estrutura do projeto (dentro do .zip)

```text
hotel-reservas/
├── main.py            Menu no terminal e fluxo do sistema
├── models.py          Classes Pessoa, Hospede, Funcionario, Quarto, Reserva e Hotel
├── requirements.txt
└── tests/
    ├── conftest.py
    └── test_models.py
```

---

Feito por [Raphael Victor](https://github.com/RaphaLima38), estudante de Análise e Desenvolvimento de Sistemas no CEUB.
