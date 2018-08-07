```

import picocli.CommandLine;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

public class Zucht {
    public static void main(String[] args) {
        char[] password1 = readPassword("Password please: ", false);
        char[] password2 = readPassword("Another password please: ", true);

        System.out.println();
        System.out.println(password1);
        System.out.println(password2);
    }


    static char[] readPassword(String prompt, boolean echoInput) {
        try {
            Object console = System.class.getDeclaredMethod("console").invoke(null);
            Method method;
            if (echoInput) {
                method = console.getClass().getDeclaredMethod("readLine", String.class, Object[].class);
                String line = (String) method.invoke(console, prompt, new Object[0]);
                return line.toCharArray();
            } else {
                method = console.getClass().getDeclaredMethod("readPassword", String.class, Object[].class);
                return (char[]) method.invoke(console, prompt, new Object[0]);
            }
        } catch (Exception e) {
            System.out.print(prompt);
            BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
            try {
                return in.readLine().toCharArray();
            } catch (IOException ex2) {
                throw new IllegalStateException(ex2);
            }
        }
    }

}
```