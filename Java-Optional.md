# Optional 
Optional acts as a container. It holds the reference and provides a method to test whether the reference inside is present or absent.

* use the Optional.of() method, which creates a new Optional object with the value passed in the 'of' method as a parameter. 

* If the value is not found or it is null that is passed into 'of', return an empty Optional that does not contain anything. `Don't say it contains a null — empty represents that the value is absent. `

* This way, we say to the caller that our method may give you a result that does not contain anything, so prepare for it.

* if(Optional.ispresent()) `if the caller forgets to do that check, it gives you a NoSuchElement exception.`

* Optional is like a warning bell. Rather than nulls coming silently, with the Optional API, developers can warn Java developers abt the null.

* Optional does not remove the null pointer exception — it warns callers to handle the absent scenarios.

* The Optional class doesn’t have any public constructor. To create an optional, you have to use `Optional.of(object)` or `Optional.ofNullable(object)`. You use the `first one if the object is never`, ever null. The `second one is used for nullable objects.`

## Using isPresent() and get()
Doing something when the value is present


     public void workWithFirstStringInDB() {
      DBConnection dB = new DBConnection();
      Optional<String> first = dB.getFirstString();
       if(first.isPresent()) {
          String value = first.get(); 
          //... 
       }
    }

## Code Example 
    public class OptionalTest {
    private static List <String> nameList = new ArrayList <String> ();
    static {
        nameList.add("Shamik");
        nameList.add("Samir");
        nameList.add("Swastika");
    }
***
    /**/
    /*public String findName(String nameToFind){
    return nameList.contains(nameToFind)?nameList.get(nameList.indexOf(nameToFind)):null;
    }*/

    public Optional <String> findName(String nameToFind) {
       return nameList.contains(nameToFind) ? Optional.of(nameList.get(nameList.indexOf(nameToFind))) : Optional.empty();
    }
***

    public static void main(String[] args) {
        OptionalTest test = new OptionalTest();
        Optional <String> searchedName = test.findName("Mayukh");
        if (searchedName.isPresent()) {
            System.out.println("HI," + searchedName.get());
        } else {
            System.out.println("Name not found");
        }
    }
   }


# Making Code Readable With Optional

    ((ApiResponseSet)Iterables.getLast(((ApiResponseList)clientApi.ascan.scans()).getItems())).getAttribute("id");

with optional 

     Optional.of(clientApi.ascan.scans())
      .map(e -> (ApiResponseList)e)
      .map(ApiResponseList::getItems)
      .map(Iterables::getLast)
      .map(e -> (ApiResponseSet)e)
      .map(e -> e.getAttribute("id"));

Cast Safe 

     public class CastUtils {
      public static <T> T as(Class<T> t, Object o) {
         return t.isInstance(o) ? t.cast(o) : null;
      }
     }

     Optional.of(clientApi.ascan.scans())
       .map(e -> CastUtils::as(ApiResponseList.class, e))
       .map(ApiResponseList::getItems)
       .map(Iterables::getLast)
       .map(e -> CastUtils::as(ApiResponseSet.class, e))
       .map(e -> e.getAttribute("id"));

Now if any cast fails or any method returns null, the end result is an empty Optional rather than an exception
