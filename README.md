import java.math.BigInteger;
import java.util.*;

public class PolynomialConstantFinderEncoded {

    // Class to store a point
    static class Point {
        BigInteger x;
        BigInteger y;

        Point(BigInteger x, BigInteger y) {
            this.x = x;
            this.y = y;
        }
    }

    public static void main(String[] args) {

        // JSON-like input: x, y encoded in arbitrary base
        // Keys are strings representing x
        Map<String, Map<String, String>> json = new HashMap<>();

        json.put("1", Map.of("base", "6", "value", "13444211440455345511"));
        json.put("2", Map.of("base", "15", "value", "aed7015a346d635"));
        json.put("3", Map.of("base", "15", "value", "6aeeb69631c227c"));
        json.put("4", Map.of("base", "16", "value", "e1b5e05623d881f"));
        json.put("5", Map.of("base", "8", "value", "316034514573652620673"));
        json.put("6", Map.of("base", "3", "value", "2122212201122002221120200210011020220200"));
        json.put("7", Map.of("base", "3", "value", "20120221122211000100210021102001201112121"));
        json.put("8", Map.of("base", "6", "value", "20220554335330240002224253"));
        json.put("9", Map.of("base", "12", "value", "45153788322a1255483"));
        json.put("10", Map.of("base", "7", "value", "1101613130313526312514143"));

        int k = 7; // minimum number of roots required
        List<Point> points = new ArrayList<>();

        // Decode x and y dynamically
        for (int i = 1; i <= k; i++) {
            Map<String, String> entry = json.get(String.valueOf(i));

            // Decode x (encoded as string number, assume decimal here)
            BigInteger x = new BigInteger(String.valueOf(i));

            // Decode y from its base
            int base = Integer.parseInt(entry.get("base"));
            String value = entry.get("value");
            BigInteger y = new BigInteger(value, base);

            points.add(new Point(x, y));
        }

        // Compute constant term c = f(0)
        BigInteger constant = lagrangeAtZero(points);

        System.out.println("Constant term (c) = " + constant);
    }

    // Lagrange interpolation at x = 0
    public static BigInteger lagrangeAtZero(List<Point> points) {
        BigInteger result = BigInteger.ZERO;

        for (int i = 0; i < points.size(); i++) {
            BigInteger xi = points.get(i).x;
            BigInteger yi = points.get(i).y;

            BigInteger numerator = BigInteger.ONE;
            BigInteger denominator = BigInteger.ONE;

            for (int j = 0; j < points.size(); j++) {
                if (i != j) {
                    BigInteger xj = points.get(j).x;

                    numerator = numerator.multiply(xj.negate()); // (-x_j)
                    denominator = denominator.multiply(xi.subtract(xj)); // (x_i - x_j)
                }
            }

            BigInteger term = yi.multiply(numerator).divide(denominator);
            result = result.add(term);
        }

        return result;
    }
}
