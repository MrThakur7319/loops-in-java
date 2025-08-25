# loops-in-java
/**
 * This class demonstrates three types of loops in Java:
 * - for loop
 * - while loop  
 * - do-while loop
 * It also shows a special case of do-while loop execution.
 */
public class Main {
    /**
     * Main method - entry point of the program
     * @param args command line arguments
     */
    public static void main(String[] args) {

        // ===== FOR LOOP DEMONSTRATION =====
        // For loop is best when you know exactly how many iterations you need
        System.out.println("for loop");
        for(int i = 1; i <= 5; i++) {  // Initialize i=1, condition i<=5, increment i++
            System.out.println("for loop i=" + i);  // Print current value of i
        }

        // ===== WHILE LOOP DEMONSTRATION =====
        // While loop checks condition first, then executes body
        System.out.println("while loop");
        int j = 10;  // Initialize counter variable
        while(j <= 15) {  // Continue as long as j is less than or equal to 15
            System.out.println("while loop j=" + j);
            j++;  // Increment j to avoid infinite loop
        }

        // ===== DO-WHILE LOOP DEMONSTRATION =====
        // Do-while loop executes body first, then checks condition
        System.out.println("do-while loop");
        int k = 20;  // Initialize counter variable
        do {
            System.out.println("do-while loop k=" + k);
            k++;  // Increment k
        }
        while (k <= 25);  // Check condition after executing the body

        // ===== SPECIAL CASE: DO-WHILE WITH FALSE CONDITION =====
        // This demonstrates that do-while always executes at least once
        System.out.println("special case of do-while");
        int x = 10;  // x is 10, which is NOT less than 5
        do {
            System.out.println("x=" + x);  // This will print once even though condition is false
        }
        while(x < 5);  // Condition is false (10 < 5), so loop exits after first iteration

        // Note: The do-while loop above executes once because it checks the condition
        // AFTER executing the body, unlike while loop which checks BEFORE
    }
}
