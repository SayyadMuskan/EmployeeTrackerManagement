# EmployeeTrackerManagement
File :-Employee.java
Employee Tracker Management is a Java console-based CRUD application
using JDBC and MySQL database.

--------------------------------------------------

## Technologies Used
- Java
- JDBC
- MySQL

--------------------------------------------------

## Package Name
com.acc

--------------------------------------------------

## File 1: Employee.java

```java
package com.acc;

public class Employee {

    private int id;
    private String name;
    private String role;
    private String department;

    public Employee() {}

    public Employee(String name, String role, String department) {
        this.name = name;
        this.role = role;
        this.department = department;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public String getRole() {
        return role;
    }

    public String getDepartment() {
        return department;
    }

    @Override
    public String toString() {
        return id + " | " + name + " | " + role + " | " + department;
    }
}
File 2: EmployeeApp.java
package com.acc;
import java.util.Scanner;

public class EmployeeApp {

    public static void main(String[] args) {

        try (Scanner sc = new Scanner(System.in)) {
            EmployeeDAO dao = new EmployeeDAO();

            while (true) {
                System.out.println("\n===== Employee Skill & Training Tracker =====");
                System.out.println("1. Add Employee");
                System.out.println("2. View Employees");
                System.out.println("3. Update Employee Role");
                System.out.println("4. Delete Employee");
                System.out.println("5. Exit");
                System.out.print("Enter choice: ");

                int choice = sc.nextInt();

                switch (choice) {
                    case 1:
                        sc.nextLine();
                        System.out.print("Name: ");
                        String name = sc.nextLine();

                        System.out.print("Role: ");
                        String role = sc.nextLine();

                        System.out.print("Department: ");
                        String dept = sc.nextLine();

                        dao.addEmployee(new Employee(name, role, dept));
                        break;

                    case 2:
                        dao.viewEmployees();
                        break;

                    case 3:
                        System.out.print("Employee ID: ");
                        int id = sc.nextInt();
                        sc.nextLine();

                        System.out.print("New Role: ");
                        String newRole = sc.nextLine();

                        dao.updateEmployee(id, newRole);
                        break;

                    case 4:
                        System.out.print("Employee ID: ");
                        int delId = sc.nextInt();
                        dao.deleteEmployee(delId);
                        break;

                    case 5:
                        System.out.println("Exiting System...");
                        System.exit(0);

                    default:
                        System.out.println("Invalid Choice!");
                }
            }
        }
    }
}
File 3: EmployeeDAO.java
package com.acc;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.Statement;
import java.sql.SQLException;

public class EmployeeDAO {

    public void addEmployee(Employee emp) {
        String sql = "INSERT INTO employees (name, role, department) VALUES (?, ?, ?)";

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setString(1, emp.getName());
            ps.setString(2, emp.getRole());
            ps.setString(3, emp.getDepartment());

            ps.executeUpdate();
            System.out.println("Employee Added Successfully!");

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public void viewEmployees() {
        String sql = "SELECT * FROM employees";

        try (Connection con = DBConnection.getConnection();
             Statement st = con.createStatement();
             ResultSet rs = st.executeQuery(sql)) {

            System.out.println("\nID | Name | Role | Department");
            System.out.println("--------------------------------");

            while (rs.next()) {
                Employee emp = new Employee(
                        rs.getString("name"),
                        rs.getString("role"),
                        rs.getString("department")
                );
                emp.setId(rs.getInt("id"));
                System.out.println(emp);
            }

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public void updateEmployee(int id, String role) {
        String sql = "UPDATE employees SET role = ? WHERE id = ?";

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setString(1, role);
            ps.setInt(2, id);

            int rows = ps.executeUpdate();
            System.out.println(rows > 0 ? "Employee Updated!" : "Employee Not Found!");

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public void deleteEmployee(int id) {
        String sql = "DELETE FROM employees WHERE id = ?";

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(sql)) {

            ps.setInt(1, id);
            int rows = ps.executeUpdate();

            System.out.println(rows > 0 ? "Employee Deleted!" : "Employee Not Found!");

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
File 4: DBConnection.java
package com.acc;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnection {

    private static final String URL =
        "jdbc:mysql://localhost:3306/employee_tracker?useSSL=false&serverTimezone=UTC";
    private static final String USER = "root";
    private static final String PASSWORD = "Root@123";

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}
