# projetofinalPOO
Arthur Laureano de Pina Pereira
Leo Krieger

projeto final de programaçao orientado a objetos 1

Projeto final de Programação Orientada a Objetos em Python. Simula um estacionamento representado por uma matriz quadrada de vagas, com vagas de carro e de moto.


## Funcionalidades
- Registrar entrada e saída de veículos (horário em hh:mm)
- Escolher a vaga ou usar a mais próxima
- Moto pode usar vaga de carro, pagando o preço de carro
- Mostrar o estacionamento, listar estacionados e buscar por placa
- Alterar placa
- Consultar vagas livres
- Estatísticas: % de carros e motos, permanência média e faturamento

## Classes

- **Veiculo**: placa, horários e cálculo do preço
- **Carro** e **Moto**: herdam de Veiculo (R$ 10/h e R$ 5/h)
- **Estacionamento**: matriz de vagas e todas as operações do menu

## Observações

- O programa só encerra quando todos os veículos tiverem saído.
- Saída com horário menor que a entrada é tratada como dia seguinte.