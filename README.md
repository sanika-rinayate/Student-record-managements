# Student-record-managements
A mini Java project to store and retrieve student details using Object-Oriented Programming and File Handling.
 
// StudentRecordManagement.java

import java.io.*;
import java.util.*;

class Student implements Serializable {
    int rollNo;
    String name;
    String course;

    public Student(int rollNo, String name, String course) {
        this.rollNo = rollNo;
        this.name = name;
        this.course = course;
    }

    public String toString() {
        return rollNo + " - " + name + " (" + course + ")";
    }
}

public class StudentRecordManagement {

    static final String FILE_NAME = "students.dat";

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n--- Student Record Management ---");
            System.out.println("1. Add Student");
            System.out.println("2. View All Students");
            System.out.println("3. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    addStudent(sc);
                    break;
                case 2:
                    viewStudents();
                    break;
                case 3:
                    System.out.println("Exiting...");
                    break;
                default:
                    System.out.println("Invalid choice!");
            }
        } while (choice != 3);

        sc.close();
    }

    static void addStudent(Scanner sc) {
        try {
            System.out.print("Enter Roll No: ");
            int roll = sc.nextInt();
            sc.nextLine(); // consume newline
            System.out.print("Enter Name: ");
            String name = sc.nextLine();
            System.out.print("Enter Course: ");
            String course = sc.nextLine();

            Student s = new Student(roll, name, course);

            FileOutputStream fos = new FileOutputStream(FILE_NAME, true);
            AppendableObjectOutputStream oos;
            if (new File(FILE_NAME).length() == 0) {
                oos = new AppendableObjectOutputStream(fos, false);
            } else {
                oos = new AppendableObjectOutputStream(fos, true);
            }
            oos.writeObject(s);
            oos.close();
            System.out.println("Student added successfully!");
        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }

    static void viewStudents() {
        try {
            File file = new File(FILE_NAME);
            if (!file.exists() || file.length() == 0) {
                System.out.println("No records found.");
                return;
            }

            FileInputStream fis = new FileInputStream(FILE_NAME);
            ObjectInputStream ois = new ObjectInputStream(fis);

            while (fis.available() > 0) {
                Student s = (Student) ois.readObject();
                System.out.println(s);
            }
            ois.close();
        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}

class AppendableObjectOutputStream extends ObjectOutputStream {
    public AppendableObjectOutputStream(OutputStream out, boolean append) throws IOException {
        super(out);
        if (append) reset();
    }

    @Override
    protected void writeStreamHeader() throws IOException {
        reset();
    }
}