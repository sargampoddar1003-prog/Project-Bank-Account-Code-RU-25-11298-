# Project-Bank-Account-Code-RU-25-11298-
import java.util.Scanner;

class BankAccount {

    int accNo;
    String name;
    double balance;

    
    void create(int a, String n, double b) {
        accNo = a;
        name = n;
        balance = b;

        System.out.println("Account Created");
    }

    
    void deposit(double amount) {
        balance = balance + amount;

        System.out.println("Money Deposited");
    }

    
    void withdraw(double amount) {

        if (amount <= balance) {
            balance = balance - amount;

            System.out.println("Money Withdrawn");
        } else {
            System.out.println("Not Enough Balance");
        }
    }

    
    void checkBalance() {
        System.out.println("Current Balance = " + balance);
    }

    
    void showDetails() {

        System.out.println("\nAccount Number : " + accNo);
        System.out.println("Name : " + name);
        System.out.println("Balance : " + balance);
    }
}

public class bankaccountproj {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        BankAccount b = new BankAccount();

        int choice;

        do {

            System.out.println("\nBANK MENU");
            System.out.println("1. Create Account");
            System.out.println("2. Deposit");
            System.out.println("3. Withdraw");
            System.out.println("4. Check Balance");
            System.out.println("5. Show Details");
            System.out.println("6. Exit");

            System.out.print("Enter Choice : ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:

                    System.out.print("Enter Account Number : ");
                    int no = sc.nextInt();

                    sc.nextLine();

                    System.out.print("Enter Name : ");
                    String n = sc.nextLine();

                    System.out.print("Enter Balance : ");
                    double bal = sc.nextDouble();

                    b.create(no, n, bal);

                    break;

                case 2:

                    System.out.print("Enter Amount : ");
                    double d = sc.nextDouble();

                    b.deposit(d);

                    break;

                case 3:

                    System.out.print("Enter Amount : ");
                    double w = sc.nextDouble();

                    b.withdraw(w);

                    break;

                case 4:

                    b.checkBalance();

                    break;

                case 5:

                    b.showDetails();

                    break;

                case 6:

                    System.out.println("Thank You");

                    break;

                default:

                    System.out.println("Wrong Choice");
            }

        } while (choice != 6);

        sc.close();
    }
}
