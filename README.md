# Student-Grade-Calculator-Beginner-
# NextGenTechs Java-Programming Internship Task 1
import java.util.*;
class Student{
    String name;
    int rollNo;
    int marks[];
    Student(String n,int roll,int marks[])
    {
        this.name=n;
        this.rollNo=roll;
         this.marks = marks;
    }
    double calcGPA()
    {
        double sum=0;
        for(int i=0;i<marks.length;i++)
        {
            sum+=marks[i];
        }
        double avg=sum/(5);
        return Math.floor(avg/10);
    }
    void studentDetails()
    {
       double gpa= calcGPA();
       char grade;
               if (gpa >= 9.0) {
            grade = 'O';
        } else if (gpa >= 8.0) {
            grade = 'A';
        } else if (gpa >= 7.0) {
            grade = 'B';
        } else if (gpa >= 6.0) {
            grade = 'C';
        } else if(gpa>=5.0){
            grade = 'D';
        }else{
            grade='F';
        }
        System.out.println("RNo => "+ this.rollNo+", Name => "+this.name + ", GPA =>" + calcGPA() + ", Grade => "+grade);
         System.out.println(); 
    }
}


class Main {
    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
         List<Student> students = new ArrayList<>();
     while(true)
     {
          System.out.println("----Student Management System----");
           System.out.println("1.Enter student details");
             System.out.println("2.Show Student Details");
             System.out.println("3.Exit");
             
              System.out.print("Enter your choice: ");
              int choice=sc.nextInt();
              switch(choice)
              {
                  case 1:{
                       System.out.print("Enter student name: ");
                       String name=sc.next();
                        System.out.print("Enter Roll No: ");
                        int roll=sc.nextInt();
                         System.out.print("Enter Marks in each subject: ");
                         int mar[]=new int[5];
                         for(int i=0;i<5;i++)
                         {
                             mar[i]=sc.nextInt();
                         }
                         Student s=new Student(name,roll,mar);
                         students.add(s);
                         System.out.println("Student added successfully!!!");
                        break;
                  }
                  case 2:{
                      
                      if(students.isEmpty())
                      {
                          System.out.println("No student details are available...");
                          return;
                      }else{
                          for(Student s:students)
                          {
                              s.studentDetails();
                          }
                      }
                      
                        break;
                  }
                  case 3:{
                      System.out.println("Exiting....");
                      return;
                  }
                  default:{
                      System.out.println("Invalid Choice.Try Again!!!");
                      break;
                  }
              }
     }
    }
}
