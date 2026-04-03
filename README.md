# Conversion-of-integer-number-to-binary-equivalent

// PART A
import java.util.Scanner;

public class IntToBinaryConversion {
    public static void main(String[] args) {
        // Create a Scanner object for user input
        Scanner inp = new Scanner(System.in);

        // Prompt the user to enter an integer
        System.out.print("Enter an integer: ");
        int number = inp.nextInt();

        // Convert the integer to binary without using built-in functions
        String binary = "";
        while (number > 0) {
            int remainder = number % 2;
            binary = remainder + binary;
            number = number/ 2;
        }

        // Display the binary representation
        System.out.println("The binary representation of is: " + binary);

    }
}

// PART B
import java.util.Scanner;

public class intToBinaryConversion {
    public static void main(String[] args) {
        Scanner inp = new Scanner(System.in);

        System.out.print("Enter an integer value: ");
        int number = inp.nextInt();

        int[] binaryArray = convertToBinary(number);

        System.out.print("The Binary equivalent is: ");
        for (int bit : binaryArray) {
            System.out.print(bit);
        }
    }

    public static int[] convertToBinary(int number) {
        if (number == 0) {
            return new int[]{0};
        }
        int[] tempBinary = new int[32]; // Temporary array to store binary digits
        int index = 0;

        while (number > 0) {
            tempBinary[index++] = number % 2;
            number = number / 2;
        }


        return binary;
    }
}

//PART C :
import java.util.Scanner;

public class IntToBinaryConversion {
    public static void main(String[] args) {
        // Create a Scanner object for user input
        Scanner inp = new Scanner(System.in);

        // Prompt the user to enter an integer
        System.out.print("Enter an integer: ");
        int number = inp.nextInt();

        // Call the user-defined function to convert the integer to binary
        String binary = convertToBinary(number);

        // Display the binary representation
        System.out.println("The binary representation is: " + binary);
    }

    // User-defined function to convert an integer to binary
    public static String convertToBinary(int number) {
        String binary = "";
        while (number > 0) {
            int remainder = number % 2;
            binary = remainder + binary;
            number = number / 2;
        }
        return binary;
    }
}
