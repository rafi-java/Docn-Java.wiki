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
