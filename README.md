import java.util.ArrayList;
import java.util.Scanner;

class Student {
    private String name;
    private ArrayList<Integer> grades;

    public Student(String name) {
        this.name = name;
        this.grades = new ArrayList<>();
    }

    public String getName() {
        return name;
    }

    public void addGrade(int grade) {
        grades.add(grade);
    }

    public double getAverage() {
        if (grades.isEmpty()) return 0;
        int sum = 0;
        for (int g : grades) sum += g;
        return (double) sum / grades.size();
    }

    public int getHighest() {
        int max = Integer.MIN_VALUE;
        for (int g : grades) max = Math.max(max, g);
        return max;
    }

    public int getLowest() {
        int min = Integer.MAX_VALUE;
        for (int g : grades) min = Math.min(min, g);
        return min;
    }

    @Override
    public String toString() {
        return "Student: " + name +
               "\nGrades: " + grades +
               "\nAverage: " + getAverage() +
               "\nHighest: " + getHighest() +
               "\nLowest: " + getLowest() + "\n";
    }
}

public class GradeTracker {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        ArrayList<Student> students = new ArrayList<>();

        System.out.println("=== Student Grade Tracker ===");

        while (true) {
            System.out.print("\nEnter student name (or 'done' to finish): ");
            String name = scanner.nextLine();

            if (name.equalsIgnoreCase("done")) break;

            Student student = new Student(name);

            while (true) {
                System.out.print(" Enter grade for " + name + " (-1 to stop): ");
                int grade = scanner.nextInt();

                if (grade == -1) break;

                student.addGrade(grade);
            }
            scanner.nextLine(); 
            students.add(student);
        }

        // Display summary
        System.out.println("\n===== SUMMARY REPORT =====");
        for (Student s : students) {
            System.out.println(s);
        }

        System.out.println("Program finished.");
        scanner.close();
    }
}
