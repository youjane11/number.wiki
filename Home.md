`import java.util.Scanner;
class  number
{
	public static void main(String[] args) 
	{
		String num ;
						Scanner Sc = new Scanner(System.in);
	
	System.out.print("ID number : " );
						 num = Sc.next();

				System.out.print(num.charAt(0));
				System.out.print(" ");
				System.out.print(num.substring(1,5));
				System.out.print(" ");
				System.out.print(num.substring(5,10));
				System.out.print(" ");
				System.out.print(num.substring(10,12));
				System.out.print(" ");
				System.out.print(num.substring(12));
				System.out.print("\n ");
	}
}
`