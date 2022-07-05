# Dexplore #
With Dexplore, you can find any obfuscated classes/methods from apk/dex/odex files.  
You can either perform static search with Dexplore cli tool, or find classes at runtime to hook with Xposed.

## Dependency

Add the dependency to your `build.gradle` file:
```Groovy
repositories {
    mavenCentral()
}
dependencies {
    implementation 'io.github.neonorbit:dexplore:VERSION'
}
```

## ReferencePool

Before start, lets talk about ReferencePool:  
A ReferencePool is an imaginary pool which contains all the References used in a class (or method).
Here References are classes, fields, methods and string literals that we use in our classes.
It's actually based on java constant pool, just a bit different.  
For instance:
```Java
public class Sample {
    static final String TAG = "MyTag";  // String literal
    Context context;
    public void init(Activiy activiy) {
      if (Build.VERSION.SDK_INT < 30) {  // Field: SDK_INT
          Util.log(getWarning());  // Method: log() and getWarning()
      } else {
          context = (Context) activiy;  // Type: Context
      }
    }
    public static String getWarning() { 
        return "Unsupported Android Version";  // String literal
    }
}
```
This is how the ReferencePool will look like:  
ReferencePool (`Sample` class):
```
- Field References:   SDK_INT
- Method References:  log(), getWarning()
- Type References:    Context
- String References:  "MyTag", "Unsupported Android Version"
```
ReferencePool (`init` method):
```
- Field References:   SDK_INT
- Method References:  log(), getWarning()
- Type References:    Context
- String References:  [EMPTY]
```
ReferencePool (`getWarning` method):
```
- Field References:   [EMPTY]
- Method References:  [EMPTY]
- Type References:    [EMPTY]
- String References:  "Unsupported Android Version"
```

## Find Classes

Now let's find an obfuscated class.  
Say we are looking for a class that contains a unique string.
```Java
package xy.z;  // Obfuscated package
public final class ObfClassAaa {  // Obfuscated class
    public void A0X() {
        Processor.process("appx_unique_token");  // Assuming no other classes have this exact string.
        // ... ... ...
    }
}
```
Our target class has a unique string in its ReferencePool.

Let's find it:
```Java
public class Example {
  public void find(String apkPath) {
    // Create a ClassFilter to match ObfClassAaa
    ClassFilter classFilter = new ClassFilter.Builder()
            .setReferenceTypes(ReferenceTypes.builder().addString().build()) // since we will check String references only.
            .setReferenceFilter(pool -> pool.stringsContain("appx_unique_token"))  // our unique string
            .build();

    // Load the apk into Dexplore
    Dexplore dexplore = DexFactory.load(apkPath);
    
    // We will talk about DexFilter later, 
    ClassData result = dexplore.findClass(DexFilter.MATCH_ALL, classFilter);

    // This is our target class
    if (result != null) Util.log("Found: " + result.clazz);  // In this case: xy.z.ObfClassAaa
    
    
    // -------------------------------------------------------------------------- //
    
    // If you want find all the classes that match the filer
    List<ClassData> results = dexplore.findClasses(DexFilter.MATCH_ALL, classFilter, -1); // find all
    
    // If you want to make sure only one class has this unique string
    List<ClassData> results = dexplore.findClasses(DexFilter.MATCH_ALL, classFilter, 2); // find first 2 matches
    if (results.size() > 1) Util.log("Class is not unique");
    
    // Add more conditions to the ClassFilter to increase search accuracy.
    // Check 'Find Methods' example below for more details.
  }
}
```

## Find Methods

Consider our obfuscated class has a method that looks like BtZ(),
```Java
package xy.z;
public final class ObfClassAaa {  // obfuscated class
    public void A0X() {
        Processor.process("appx_unique_token");  // Assuming no other classes have this exact string.
    }
    public static int BtZ(ActivityManager am, boolean flag) {  // obfuscated method
        if (am.isLowRamDevice()) {  // remember this method reference: isLowRamDevice
            return Something.get();
        }
        return 0;
    }
}
```
Our target method has a unique method reference 'isLowRamDevice' and its class still has the unique string.

Let's find the BtZ() method:
```Java
public class Example {
  public void find(String apkPath) {
    // Create a ClassFilter to match ObfClassAaa
    ClassFilter classFilter = new ClassFilter.Builder()
            .setReferenceTypes(ReferenceTypes.builder().addString().addMethod().build())  // we will check string and method refs from reference pool
            .setReferenceFilter(pool ->
                    pool.stringsContain("appx_unique_token") &&  // our unique string
                    pool.methodsContain("isLowRamDevice") // check whether the class pool has 'isLowRamDevice()' method. (to search more accurately)
            )
            .setModifiers(Modifier.PUBLIC | Modifier.FINAL)  // Search in public final class only (our class is 'public final')
            .setInterfaces(Collections.emptyList()) // it doesn't have any interface. (skip all classes with interfaces)
            .setSuperClass(Object.class.getName()) // it doesn't have any explicit super class, which means Object is the super class.
            .build();

    // Create a MethodFilter to match BtZ() method
    MethodFilter methodFilter = new MethodFilter.Builder()
            .setReferenceTypes(ReferenceTypes.builder().addMethod().build())  // we will check only method refs from reference pool
            .setReferenceFilter(pool -> pool.contains("isLowRamDevice"))  // our target method reference pool has this reference
            .setReturnType(int.class.getName())  // return type is "int"
            .setParamList(Arrays.asList("android.app.ActivityManager", "boolean")) // we know the param list of BtZ()
            //.setParamSize(2) // or set param size instead of param list, in case parameters are also obfuscated
            .setModifiers(Modifier.PUBLIC | Modifier.STATIC)  // if you want to make the query more unique
            .build();
    //  If you are confused, take a look at ReferencePool section again.

    // Load the apk into Dexplore
    Dexplore dexplore = DexFactory.load(apkPath);

    MethodData result = dexplore.findMethod(DexFilter.MATCH_ALL, classFilter, methodFilter);

    // This is our target method
    if (result != null) {
        Util.log("Method: " + result.method);  // In this case: BtZ
        Util.log("Declaring class: " + result.clazz);  // xy.z.ObfClassAaa
        Util.log("Parameters: " + result.params[0] + result.params[1]);
    }

    // Read javadocs of all filter methods
  }
}
```

## DexFilter

DexFilter example:
```Java
public class Example {
  public void find(String apkPath) {
    // if your apk has multiple dex files, you can provide a dex filter to speed up the search
    DexFilter dexFilter = new DexFilter.Builder()
            .setReferenceTypes(ReferenceTypes.builder().addString().build())
            // Analyze only dex file that has this string in its reference pool.
            // Checking whether a dex file has a reference is much faster than checking each classes.
            .setReferenceFilter(ReferenceFilter.contains("appx_unique_token"))
            // If you know which dex file has the class, specify it. (it doesn't change often)
            // Setting a preferred dex file will analyze it first. 
            .setPreferredDexNames("classes4.dex") // analyze classes4.dex first.
            .build();

    // Additionally, you can set option to load root dex files only. (classes.dex, classes2.dex, ...)
    // This will avoid verifying (whether dex or not) thousands of non-dex file from the apk. 
    DexOptions options = new DexOptions();
    options.rootDexOnly = true;
    DexFactory.load(apkPath, options).findClass(dexFilter, classFilter);
  }
}
```


## Deep Searching

What if the class we are trying to find doesn't have any unique property?  
In that case, find out all the usages of that class. If another unique class uses our target class, find that unique class first and then extract the target class.

Say we are trying to find a class named ObfClassBBB, which doesn't have any unique properties.
But we know another obfuscated class ObfClassAaa that uses our target class.
```Java
package xy.z;
public class ObfClassAaa { // a random obfuscated class
    public ObfClassAaa(ObfClassBBB param) {  // ObfClassBBB: our target class
        // ...
    }
    public void A0X() {
        Processor.process("appx_unique_token");
        ObfClassBBB obj = new ObfClassBBB("id", 1);  // ObfClassBBB() our target class constructor
    }
}
```

Let's find it:
```Java
public class Example {
  public void find(String apkPath) {
    // Our goal is to find ObfClassBBB, but it doesn't have any unique properties.
    // So, let's find the ObfClassAaa first.

    Dexplore dexplore = DexFactory.load(apkPath);

    // Create a ClassFilter to find ObfClassAaa
    ClassFilter classFilter = new ClassFilter.Builder()
            .setReferenceTypes(ReferenceTypes.builder().addString().build())
            .setReferenceFilter(pool -> pool.stringsContain("appx_unique_token"))
            .build();

    // helperClass: ObfClassAaa 
    ClassData helperClass = dexplore.findClass(DexFilter.MATCH_ALL, classFilter);
    if (helperClass == null) return; // failed

    // First approach, the parameter of ObfClassAaa constructor is our target class (ObfClassBBB)
    List<MethodData> constructors = helperClass.getMethods() // Extract the constructor from its method list 
            .stream().filter(m ->
                    m.method.equals("<init>") &&  // <init> is the name of constructor
                    m.params.length == 1  // just in case there are multiple constructor
            ).collect(Collectors.toList());
    if (constructors.size() != 1) return; // further confirmation

    // target: ObfClassBBB
    Util.log("Result: " + constructors.get(0).params[0]);  // the parameter of the constructor is our target class (ObfClassBBB)

    // ------------------------------------------------------------------------------------- //

    // Alternative approach: (This one is little confusing, read carefully)
    // A0X() method creates an instance of ObfClassBBB class, 
    // which means A0X()'s reference pool contains the constructor of ObfClassBBB.

    // A0X() is also obfuscated, so extract the A0X() method by checking its reference pool
    MethodData A0X = helperClass.getMethods()
            .stream().filter(m ->
                    m.getReferencePool().contains("appx_unique_token") // A0X() contains this string
            ).findFirst().orElse(null);
    if (A0X == null) return; // failed

    // Now extract our target class (ObfClassBBB) from the reference pool of A0X()

    // new ObfClassBBB("id", 1);   
    // This is a constructor, which means A0X() ReferencePool contains it in the form of a method reference.

    // Extract the method reference of the constructor first.
    List<MethodRefData> mRefs = A0X.getReferencePool() // ReferencePool of A0X() method
            .getMethodSection().stream()  // we are looking for method references
            .filter(ref ->
                    // match constructors only
                    ref.getName().equals("<init>") &&
                    // match only if it has 'String' and 'int' parameters. (our constructor has these two params)
                    ref.getParameterTypes().equals(Arrays.asList("java.lang.String", "int"))
            ).collect(Collectors.toList());
    // let's hope there is only one constructor with such signature
    if (mRefs.size() != 1) return; // assumption failed

    // target: ObfClassBBB
    Util.log("Result: " + mRefs.get(0).getDeclaringClass());  // declaring class of the constructor 'ObfClassBBB("id", 1)' is our target class (ObfClassBBB)
  }
}
```
This is just an example. You can find your target class in so many ways.


## Command Line Tool

- Print help:  
  `java -jar Dexplore.jar`

- Find classes:  
  `java -jar Dexplore.jar input.apk -t c -rt s -ref "A unique string inside the class"`  
  `java -jar Dexplore.jar input.apk -t c -rt s -ref "A unique string inside the class" "AnotherString"`  
  `java -jar Dexplore.jar input.apk -t c -rt sm -ref "A unique string inside the class" "aMethodName"`

- Find methods:  
  `java -jar Dexplore.jar input.apk -t m -rt s -ref "A unique string inside the method"`

- Find all classes from multiple versions of an app:  
  `java -jar Dexplore.jar input-v1.apk input-v2.apk input-v3.apk -t c -rt s -ref "A_unique_string"`

- Print the list of references a class has:  
  `java -jar Dexplore.jar input.apk -c pkg.ClassNameA -d c`  
  `java -jar Dexplore.jar input.apk -t c -rt s -ref "A_unique_string" -d c`  

- Print the list of references a method has:  
  `java -jar Dexplore.jar input.apk -t m -rt s -ref "A_unique_string" -d m`  

- Generate java/smali source files of classes:  
  `java -jar Dexplore.jar input.apk -t c -rt s -ref "A_unique_string" -s`  
  `java -jar Dexplore.jar input.apk -c pkg.ClassName1 pkg.className2 pkg.className3 -s`  
