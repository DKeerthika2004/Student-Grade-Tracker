public class Student {
	String name;
	int mark;
	Student(String name,int mark){
		this.name=name;
		this.mark=mark;
	}
	
}
import java.util.ArrayList;
import java.util.Scanner;

public class StudentsGradeTracker {
		public static void main(String args[]) {
			Scanner scan=new Scanner(System.in);
			ArrayList<Student>Students=new ArrayList<>();
			while(true) {
				System.out.println("\n---Student Grade Tracker-----");
				System.out.println("1.Add Student");
				System.out.println("2.View Report");
				System.out.println("3.Exit");
				System.out.print("Enter your choice: ");
				
				int choice=scan.nextInt();
				scan.nextLine();
				
				if(choice==1) {
					System.out.print("Enter Student name: ");
					String name=scan.nextLine();
					System.out.print("Enter Student mark: ");
					int mark=scan.nextInt();
					scan.nextLine();
					Students.add(new Student(name,mark));
					System.out.println("Student data is added!");
				}
				else if(choice==2) {
					if(Students.isEmpty()) {
						System.out.println("No Student data is found here!");
						}
					else {
						printReport(Students);
					}
					
				}
				else if(choice==3) {
					System.out.println("Exiting program:");
					break;
				}
				else {
					System.out.println("Invalid choice try again!");
					}
				}
			scan.close();
			}
		public static void printReport(ArrayList<Student>Students) {
			int total=0;
			int highest=Integer.MIN_VALUE;
			int lowest=Integer.MAX_VALUE;;
			String topStudent=" ";
			String lowestStudent=" ";
			
			System.out.println("\n----Student Report----: ");
			for(Student s:Students) {
			System.out.println("Student name:" +s.name);
			System.out.println("Student mark:" +s.mark);
			total +=s.mark;
			if(s.mark>highest) {
				highest=s.mark;
				topStudent=s.name;
			}
			if(s.mark<lowest) {
				lowest=s.mark;
				lowestStudent=s.name;
			}
			}
			double average=(double)total/Students.size();
			System.out.println("\nAverage score:" +average);
			System.out.println("Highest Score: " + highest + " (" + topStudent + ")");
	        System.out.println("Lowest Score: " + lowest + " (" + lowestStudent + ")");
		}
	}

