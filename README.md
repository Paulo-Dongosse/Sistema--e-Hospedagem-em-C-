# 🏨 Sistema de Hospedagem — Projeto Bootcamp DIO.me

<p align="center">
  <img src="./diagrama_classe_hotel.png" alt="Diagrama de Classes - Projeto de Hospedagem" width="600" style="border-radius: 12px; box-shadow: 0 4px 10px rgba(0,0,0,0.3);" />
</p>

## 📘 Sobre o Projeto
Este projeto foi desenvolvido como desafio prático no **Bootcamp da [DIO.me](https://www.dio.me/)**, com o objetivo de aplicar na prática os princípios da **Programação Orientada a Objetos (POO)** em **C#**.

O sistema simula a **gestão de hospedagens em um hotel**, permitindo cadastrar hóspedes, definir suítes, calcular o valor total das diárias e aplicar descontos automáticos conforme o tempo de permanência.

---

## 🧩 Estrutura do Sistema

O projeto é composto por três classes principais:

### 👤 Pessoa
Representa um hóspede do hotel, contendo:
- `Nome`
- `Sobrenome`
- `NomeCompleto` — propriedade calculada automaticamente.

### 🏠 Suite
Modela a suíte do hotel, com as seguintes propriedades:
- `TipoSuite`
- `Capacidade` (número máximo de hóspedes)
- `ValorDiaria`

### 📅 Reserva
Gerencia as reservas realizadas, permitindo:
- Cadastrar hóspedes e suíte
- Calcular valor total da diária
- Validar capacidade da suíte
- Aplicar **desconto de 10%** para reservas com **10 dias ou mais**

---

## 💡 Lógica de Negócio
O valor total da reserva é calculado multiplicando a diária pelo número de dias reservados.  
Caso o cliente fique **10 dias ou mais**, é aplicado **automáticamente um desconto de 10%** no valor final.

```csharp
decimal valor = DiasReservados * Suite.ValorDiaria;

if (DiasReservados >= 10)
{
    valor -= valor * 0.10M; // Desconto de 10%
}
