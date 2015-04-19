  
public class   somme {

	public static void main(String[] args) {
		 int[][]A={{5,2,3}, {3,6,3}};
		 int[][]B={{6,4,0}, {9,8,1}};
		 int[][]C;
		 
		C=new int[3][2];
		 int  x,i,j,y;
		 for(i=0;i<3;i++)
		     {
		     for( j=0;j<2;j++)
		         {
		    	 {
		            
		            {
		     x=A[j][i];
		     y=B[j][i];
		    C[i][j] = x+y  ;
		 
		     }		             }
		         }
		     }	            
		 for(i=0;i<3;i++)
		     {
		     for( j=0;j<2;j++)
		         {         
		 System.out.print("  C["+i+"]["+j+"]="+C[i][j]);
		    
		           }
		     System.out.println();
		         
		     }    
		 }
		 } 
		  
		  
 
