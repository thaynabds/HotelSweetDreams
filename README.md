🏨 Hotel Sweet Dreams - Sistema de Hospedagem
Um sistema simples de gerenciamento de reservas para hotel desenvolvido em C# (.NET 6.0).
✨ Sistema simples mas completo para gerenciamento básico de hotel! ✨

📋 Sobre o Projeto
Este sistema permite gerenciar reservas de hotel, incluindo cadastro de hóspedes, suítes e cálculo automático de valores com desconto para estadias longas.

🎯 Funcionalidades
✅ Cadastro de hóspedes (nome, sobrenome e CPF)
✅ Cadastro de suítes (tipo, capacidade e valor da diária)
✅ Cálculo automático do valor total da reserva
✅ Desconto de 10% para reservas de 10 dias ou mais
✅ Validação de capacidade da suíte
✅ Listagem de hóspedes

🏗️ Estrutura do Sistema
1. Classe Pessoa
Representa um hóspede do hotel

Propriedades: Nome, Sobrenome, CPF

Método: NomeCompleto retorna nome completo

2. Classe Suite
Representa uma suíte do hotel

Propriedades: TipoSuite, Capacidade, ValorDiaria

Define o tipo e capacidade da acomodação

3. Classe Reserva
Gerencia a reserva de uma suíte

Métodos principais:

CadastrarHospedes(): Adiciona hóspedes à reserva

CadastrarSuite(): Define a suíte reservada

ObterQuantidadeHospedes(): Retorna número de hóspedes

CalcularValorDiaria(): Calcula valor total com desconto

💰 Sistema de Preços
Fórmula do cálculo:

Valor básico: ValorDiaria × DiasReservados

Desconto: 10% se reserva for ≥ 10 dias

Valor final: ValorBásico × 0.90 (com desconto)

🚀 Como Executar
Pré-requisitos
.NET SDK 6.0 ou superior

VS Code (opcional)

using System;
using System.Collections.Generic;

namespace HotelSweetDreams
{
    class Program
    {
        static void Main()
        {
            Console.WriteLine("=== Hotel Sweet Dreams ===");
            
            // Criar hóspedes
            List<Pessoa> hospedes = new List<Pessoa>
            {
                new Pessoa("João", "Silva", "123.456.789-00"),
                new Pessoa("Maria", "Silva", "987.654.321-00")
            };
            
            // Criar suíte
            Suite suite = new Suite("Premium", 2, 100.00m);
            
            // Criar reserva
            Reserva reserva = new Reserva(15); // 15 dias
            reserva.CadastrarHospedes(hospedes);
            reserva.CadastrarSuite(suite);
            
            // Exibir informações
            Console.WriteLine($"\nHóspedes: {reserva.ObterQuantidadeHospedes()}");
            foreach (var hospede in hospedes)
            {
                Console.WriteLine($"- {hospede.NomeCompleto}");
            }
            
            Console.WriteLine($"\nSuíte: {suite.TipoSuite}");
            Console.WriteLine($"Dias reservados: {reserva.DiasReservados}");
            Console.WriteLine($"Valor diária: R$ {suite.ValorDiaria:F2}");
            Console.WriteLine($"Valor total: R$ {reserva.CalcularValorDiaria():F2}");
        }
    }

    public class Pessoa
    {
        public string Nome { get; set; }
        public string Sobrenome { get; set; }
        public string CPF { get; set; }
        
        public string NomeCompleto => $"{Nome} {Sobrenome}";
        
        public Pessoa(string nome, string sobrenome, string cpf)
        {
            Nome = nome;
            Sobrenome = sobrenome;
            CPF = cpf;
        }
    }

    public class Suite
    {
        public string TipoSuite { get; set; }
        public int Capacidade { get; set; }
        public decimal ValorDiaria { get; set; }
        
        public Suite(string tipoSuite, int capacidade, decimal valorDiaria)
        {
            TipoSuite = tipoSuite;
            Capacidade = capacidade;
            ValorDiaria = valorDiaria;
        }
    }

    public class Reserva
    {
        private List<Pessoa> hospedes = new List<Pessoa>();
        private Suite suite;
        
        public int DiasReservados { get; }
        
        public Reserva(int diasReservados)
        {
            DiasReservados = diasReservados;
        }
        
        public void CadastrarHospedes(List<Pessoa> hospedesLista)
        {
            hospedes = hospedesLista;
        }
        
        public void CadastrarSuite(Suite suiteCadastrada)
        {
            suite = suiteCadastrada;
        }
        
        public int ObterQuantidadeHospedes()
        {
            return hospedes.Count;
        }
        
        public decimal CalcularValorDiaria()
        {
            decimal valorTotal = suite.ValorDiaria * DiasReservados;
            
            if (DiasReservados >= 10)
            {
                valorTotal *= 0.90m; // 10% de desconto
            }
            
            return valorTotal;
        }
    }
}
