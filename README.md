# Day_3
Q1:Write a program that takes input from the user and creates an object of a class named 'Person'. The 'Person' class should have two member variables: 'name' and 'age'. The program should prompt the user to enter their name and age, create a 'Person' object with the entered values, and then display the name and age of the person.
import java.util.Scanner;

public class Person {
    // TODO: Define the 'Person' class with 'name' and 'age' member variables
    String name;
    int age;

    public static void main(String[] args) {
        // TODO: Write your code here
        Scanner sc = new Scanner(System.in);
        Person p = new Person();
        p.name=sc.nextLine();
        p.age=Integer.parseInt(sc.nextLine());
        System.out.println("Name: " + p.name);
        System.out.println("Age: " + p.age );
    }
}
Q2:Find the sum of the digits using recursion
import java.util.Scanner;
public class Main {

    public static void main(String[] args) {

        //write your answer here
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        System.out.println(sumofdigits(n));
    }
    public static int sumofdigits(int n){
        if(n==0){
            return 0;
        }
        return (n%10)+sumofdigits(n/10);
    }
}
Q3:Create a Java class named Book to represent a book. The class should have the following features:

Instance Variables:title (String): to store the title of the book.author (String): to store the name of the author.year (int): to store the publication year of the book.
public class Main {

    public static void main(String[] args) {

        //write your answer here
        Book b1 = new Book();
        System.out.println("Book 1:");
      // call displayInfo();
        b1.displayInfo();

        Book b2 = new Book("Java Programming", "Sakshi", 2024);
        System.out.println("Book 2:");
        // call displayInfo();
        b2.displayInfo();
    }
}
    class Book{
        String title;
        String author;
        int year;

        Book(){
            title = "Not specified";
            author = "Unknown";
            year = 0;
        }
        Book(String title, String author, int year){
            this.title = title;
            this.author=author;
            this.year = year;
        }
    
    public void displayInfo() {
        System.out.println("Title: " + title);
        System.out.println("Author: " + author);
        System.out.println("Year: " + year);
        System.out.println();
    }
Q4:Create one default constructor to initialize the fields as default values to calculate volume of the cube and one parameterized constructor to pass parameters and initialize them accordingly. You can pass 3 integer parameters at runtime 
import java.util.Scanner;
public class Main {

    public static void main(String[] args) {
        Scanner sc =new Scanner(System.in);
        Cuboid cuboid1 = new Cuboid();
        System.out.println("Constructor without parameter");
        cuboid1.displayVolume();

        int l = sc.nextInt();
        int b = sc.nextInt();
        int h = sc.nextInt();
        Cuboid cuboid2 = new Cuboid(l,b,h);

        System.out.println("Constructor with parameter");
        cuboid2.displayVolume();
    }
}

class Cuboid{
    int length, breadth, height;

    Cuboid(){
        length = 10;
        breadth = 10;
        height = 10;
    }
    Cuboid(int l, int b, int h){
        length = l;
        breadth = b;
        height = h;
    }
    void displayVolume(){
        System.out.println("Volume is "+(length*breadth*height*1.0));
    }
}
    
