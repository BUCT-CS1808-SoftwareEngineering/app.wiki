# API请求工具类

该工具类是对`HttpRequest`类的封装，其中定义了API服务器的地址：

```java    /**
/**
 * API地址
 */
private static final String ADDRESS = "http://149.129.54.32:8080";
```

一般不需要变动。

其中包含的`request`方法，为API请求方法：

```java
/**
 * @param context 应用上下文
 * @param api api接口地址，其中包含了请求的接口地址以及请求方法
 * @param params 传递的请求参数
 * @param success 请求成功的回调函数，这里的请求成分代表HTTP请求成功，并不代表执行的操作成功，比如登陆状态失效或者参数格式错误，也会调用此回调，需要根据具体的文档查看返回的内容来判断是否操作成功
 * @param error 请求失败的回调函数，当发生HTTP错误的时候，比如HTTP CODE 500， HTTP CODE 404等情况
 */
public static void request(Context context, ApiPath api, JSONObject params, RequestListener success, RequestListener error);
```

# 使用方法

1. 在`ApiPath`中定义接口的地址以及方法

   `ApiPath`是一个枚举类，其中统一定义了所有的接口地址，集中定义的意义在于方便统一变更

   因此需要先在此定义接口地址以及请求方法，例如获取博物馆信息接口定义如下：

   ```java
   GET_MUSEUM_INFO("/api/museum/info", Request.Method.GET);
   ```

   其中第一个参数是接口地址，第二个参数是接口的使用方法

   假如有一个创建用户的接口，接口地址为`/api/user`，需要使用POST方法，则需要如下定义：

   ```java
   ADD_USER("/api/user", Request.Method.POST);
   ```

   其在`ApiPath`类中定义，

   ```java
   public enum ApiPath {
       // 获取博物馆信息
       GET_MUSEUM_INFO("/api/museum/info", Request.Method.GET);
       // 在此添加即可
       ADD_USER("/api/user", Request.Method.POST);
       
       
       // 以下固定代码不要动
       private final String path;
       private final int method;
       private ApiPath(String path, int method) {
           this.path = path;
           this.method = method;
       }
       public String getPath() {
           return path;
       }
       public int getMethod() {
           return method;
       }
   }
   
   ```

   定义好之后就可以使用`ApiPath.ADD_USER`获取到刚才定义的地址。

2. 调用请求函数

   确保已经定义好了API地址的枚举之后，可以传入`request`函数进行请求，例如在`MapFragmentNav.java`文件中

    ```java
    JSONObject params = new JSONObject();
    try {
        params.put("pageSize", 10);
        params.put("pageIndex", 1);
        params.put("muse_Name", name);
    }
    catch (JSONException e) {
   
    }
    ApiTool.request(ctx, ApiPath.GET_MUSEUM_INFO, params, (JSONObject rep) -> {
        // 请求成功，rep为请求获得的数据对象
    }, (JSONObject error) -> {
        // 请求失败
    });
   
    ```

   其中，`ApiPath.GET_MUSEUM_INFO`的定义如1中所示。

   其中请求失败后传入的`JSONObject error`对象中，包含了三条信息，其构造原型如下：

   ```java
   errorJson.put("message", repError.getMessage());
   errorJson.put("networkTimeMs", repError.getNetworkTimeMs());
   errorJson.put("localizedMessage", repError.getLocalizedMessage());
   ```

   因此可以通过`error.getString()`获得对应的消息。
