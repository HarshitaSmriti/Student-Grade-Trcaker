import java.util.*;

public class StudentGradeTracker {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        ArrayList<Integer> grades = new ArrayList<>();
        System.out.print("Enter number of students: ");
        int n = sc.nextInt();
        for(int i=0;i<n;i++){
            System.out.print("Enter grade of student " + (i+1) + ": ");
            grades.add(sc.nextInt());
        }
        int sum=0, max=grades.get(0), min=grades.get(0);
        for(int g:grades){
            sum+=g;
            if(g>max) max=g;
            if(g<min) min=g;
        }
        double avg=(double)sum/n;
        System.out.println("\n--- Grade Summary ---");
        System.out.println("Grades: " + grades);
        System.out.println("Average: " + avg);
        System.out.println("Highest: " + max);
        System.out.println("Lowest: " + min);
    }
}
