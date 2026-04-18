# Abcd
import java.util.*;

public class BigSmallPredictor {

    public static String predict(String[] results) {
        // results[0] = 5th last
        // results[4] = last

        String last = results[4];

        // Count streak from end
        int streak = 1;
        for (int i = 3; i >= 0; i--) {
            if (results[i].equals(last)) {
                streak++;
            } else {
                break;
            }
        }

        // Rule 1: If 3 same → reverse
        if (streak >= 3) {
            return last.equals("B") ? "S" : "B";
        }

        // Rule 2: Alternating pattern
        boolean alternating = true;
        for (int i = 1; i < 5; i++) {
            if (results[i].equals(results[i - 1])) {
                alternating = false;
                break;
            }
        }

        if (alternating) {
            return last.equals("B") ? "S" : "B";
        }

        // Rule 3: Count total
        int big = 0, small = 0;
        for (String r : results) {
            if (r.equals("B")) big++;
            else if (r.equals("S")) small++;
        }

        if (big > small) return "B";
        if (small > big) return "S";

        // Default → follow last
        return last;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("Enter results from 5th last → last:");

        String[] results = new String[5];

        for (int i = 0; i < 5; i++) {
            System.out.print("Input " + (i + 1) + ": ");
            results[i] = sc.next().toUpperCase();
        }

        String prediction = predict(results);

        System.out.println("Next Prediction: " + prediction);

        sc.close();
    }
}
