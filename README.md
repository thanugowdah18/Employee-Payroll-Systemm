# Employee-Payroll-Systemm
Employee Payroll System
import java.util.ArrayList;
import java.util.Scanner;

class Employee {
    private int empId;
    private String name;
    private double basicSalary;

    public Employee(int empId, String name, double basicSalary) {
        this.empId = empId;
        this.name = name;
        this.basicSalary = basicSalary;
    }

    public int getEmpId() {
        return empId;
    }

    public void displayDetails() {
        double hra = basicSalary * 0.20; // 20% HRA
        double da = basicSalary * 0.10;  // 10% DA
        double grossSalary = basicSalary + hra + da;

        System.out.println("Employee ID : " + empId);
        System.out.println("Name        : " + name);
        System.out.println("Basic Salary: ₹" + basicSalary);
        System.out.println("HRA (20%)   : ₹" + hra);
        System.out.println("DA (10%)    : ₹" + da);
        System.out.println("Gross Salary: ₹" + grossSalary);
        System.out.println("------------------------------");
    }
}

public class EmployeePayrollSystem {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        ArrayList<Employee> employees = new ArrayList<>();

        int choice;

        do {
            System.out.println("\n===== EMPLOYEE PAYROLL SYSTEM =====");
            System.out.println("1. Add Employee");
            System.out.println("2. View All Employees");
            System.out.println("3. Search Employee");
            System.out.println("4. Exit");
            System.out.print("Enter your choice: ");

            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter Employee ID: ");
                    int id = sc.nextInt();
                    sc.nextLine();

                    System.out.print("Enter Employee Name: ");
                    String name = sc.nextLine();

                    System.out.print("Enter Basic Salary: ");
                    double salary = sc.nextDouble();

                    employees.add(new Employee(id, name, salary));
                    System.out.println("Employee added successfully!");
                    break;

                case 2:
                    if (employees.isEmpty()) {
                        System.out.println("No employee records found.");
                    } else {
                        System.out.println("\nEmployee Payroll Details:");
                        for (Employee emp : employees) {
                            emp.displayDetails();
                        }
                    }
                    break;

                case 3:
                    System.out.print("Enter Employee ID to search: ");
                    int searchId = sc.nextInt();

                    boolean found = false;
                    for (Employee emp : employees) {
                        if (emp.getEmpId() == searchId) {
                            emp.displayDetails();
                            found = true;
                            break;
                        }
                    }

                    if (!found) {
                        System.out.println("Employee not found.");
                    }
                    break;

                case 4:
                    System.out.println("Exiting Payroll System...");
                    break;

                default:
                    System.out.println("Invalid choice. Try again.");
            }

        } while (choice != 4);

        sc.close();
    }
}
