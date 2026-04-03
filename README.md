#Sistema de Pagamento com Design Patterns
#Descrição

Este projeto demonstra a aplicação de padrões de projeto utilizando Java puro. O sistema simula diferentes formas de pagamento, permitindo a escolha dinâmica da estratégia em tempo de execução.

#Padrões utilizados
Strategy

O padrão Strategy permite definir uma família de algoritmos e torná-los intercambiáveis.

#Implementações:

CreditCardPayment
PixPayment
BoletoPayment
Factory

#O padrão Factory centraliza a criação de objetos, evitando acoplamento direto.

Classe responsável:

PaymentFactory
Estrutura do projeto
src/
├── strategy/
├── factory/
├── service/
└── Main.java
Código completo
Main.java
import factory.PaymentFactory;
import service.PaymentService;
import strategy.PaymentStrategy;

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.println("Escolha o método de pagamento:");
        System.out.println("1 - Cartão de Crédito");
        System.out.println("2 - Pix");
        System.out.println("3 - Boleto");

        int option = scanner.nextInt();

        PaymentStrategy strategy = PaymentFactory.createPayment(option);
        PaymentService service = new PaymentService(strategy);

        System.out.println("Digite o valor:");
        double value = scanner.nextDouble();

        service.processPayment(value);
    }
}
strategy/PaymentStrategy.java
package strategy;

public interface PaymentStrategy {
    void pay(double amount);
}
strategy/CreditCardPayment.java
package strategy;

public class CreditCardPayment implements PaymentStrategy {

    @Override
    public void pay(double amount) {
        System.out.println("Pagamento de R$ " + amount + " realizado com Cartão de Crédito.");
    }
}
strategy/PixPayment.java
package strategy;

public class PixPayment implements PaymentStrategy {

    @Override
    public void pay(double amount) {
        System.out.println("Pagamento de R$ " + amount + " realizado via Pix.");
    }
}
strategy/BoletoPayment.java
package strategy;

public class BoletoPayment implements PaymentStrategy {

    @Override
    public void pay(double amount) {
        System.out.println("Pagamento de R$ " + amount + " gerado via Boleto.");
    }
}
factory/PaymentFactory.java
package factory;

import strategy.*;

public class PaymentFactory {

    public static PaymentStrategy createPayment(int option) {
        switch (option) {
            case 1:
                return new CreditCardPayment();
            case 2:
                return new PixPayment();
            case 3:
                return new BoletoPayment();
            default:
                throw new IllegalArgumentException("Opção inválida");
        }
    }
}
service/PaymentService.java
package service;

import strategy.PaymentStrategy;

public class PaymentService {

    private PaymentStrategy strategy;

    public PaymentService(PaymentStrategy strategy) {
        this.strategy = strategy;
    }

    public void processPayment(double amount) {
        strategy.pay(amount);
    }
}
#Como executar
Compilar
javac Main.java
Executar
java Main
#Funcionamento
O usuário escolhe o método de pagamento
Informa o valor
O sistema aplica a estratégia correspondente
#Objetivo

Demonstrar a aplicação prática dos padrões Strategy e Factory
