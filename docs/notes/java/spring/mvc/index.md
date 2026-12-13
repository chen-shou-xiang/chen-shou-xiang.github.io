---
title: Spring MVC
createTime: 2026/02/14 17:47:54
permalink: /java/spring/3ri651f3/
---

### 一、手动集成 Tomcat 应用

手动使用 Spring Boot 的嵌入式 Web 容器基础设施，加上 Spring MVC 的核心组件，自己搭了一个类似 Spring Boot 内嵌 Tomcat 启动 MVC 的流程：
:::details AnnotationConfigServletWebServerApplicationContext
```java
public class WebContainerDemo {
    public static void main(String[] args) throws Exception {
        AnnotationConfigServletWebServerApplicationContext applicationContext
                = new AnnotationConfigServletWebServerApplicationContext(WebConfig.class);
    }

    static class WebConfig {
        @Bean
        public ServletWebServerFactory servletWebServerFactory() {
            // 使用Tomcat服务器，也可配置jetty等Web服务器
            return new TomcatServletWebServerFactory();
        }
        @Bean
        public DispatcherServlet dispatcherServlet() {
            return new DispatcherServlet();
        }
        @Bean
        public DispatcherServletRegistrationBean registrationBean(DispatcherServlet dispatcherServlet) {
            // 将DispatcherServlet注册绑定到Tomcat中，在此处可配置DispatcherServlet，如懒加载等
            DispatcherServletRegistrationBean dispatcherServletRegistrationBean = new DispatcherServletRegistrationBean(dispatcherServlet, "/");
            // 启动时加载 (默认首次访问时才加载)
            dispatcherServletRegistrationBean.setLoadOnStartup(1);
            return dispatcherServletRegistrationBean;
        }

        @Bean
        public RequestMappingHandlerMapping requestMappingHandlerMapping() {
            return new RequestMappingHandlerMapping();
        }

        @Bean MyRequestMappingHandlerAdapter requestMappingHandlerAdaptor() {
            // 重写父类的 invokeHandlerMethod 方法，但只是改为 public 以便测试，父类实现逻辑不变
            return new MyRequestMappingHandlerAdapter();
        }

        @Bean
        public MyController myController() {
            return new MyController();
        }

    }

    @org.springframework.stereotype.Controller
    static class MyController {

        @GetMapping("/hello1")
        public ModelAndView hello1() {
            System.out.println("hello1 handlerMethod execute!");
            return null;
        }

        @PostMapping("/hello2")
        public String hello2() {
            return "hello2 mvc Web!";
        }
    }
}
```
访问 http://localhost:8080/hello 即可

:::

### 二、DispacherServlet

`DispatcherServlet` 本质是一个继承 HttpServlet 的 Servlet，由 Servlet 容器（如 Tomcat）注册、初始化和调用其 service 方法，作为 Spring MVC 的前端控制器统一接收 HTTP 请求并分发给对应的处理器。

从其初始化源码得知他有以下功能:
```java
protected void initStrategies(ApplicationContext context) {
    // 初始化文件上传解析器，用于处理 multipart/form-data 类型的请求（文件上传）
    this.initMultipartResolver(context);

    // 初始化国际化解析器，用于处理请求中的 Locale 信息，实现国际化功能
    this.initLocaleResolver(context);

    // 初始化主题解析器，用于解析请求中使用的主题，实现主题切换功能
    this.initThemeResolver(context);

    // 初始化处理器映射器，根据请求找到对应的 Handler（Controller 方法）
    this.initHandlerMappings(context);

    // 初始化处理器适配器，负责执行找到的 Handler，包括参数解析、校验等功能（调用 Controller 方法）
    this.initHandlerAdapters(context);

    // 初始化异常解析器，处理 Handler 执行过程中抛出的异常，返回合适的错误视图
    this.initHandlerExceptionResolvers(context);

    // 初始化请求到视图名转换器，当 Handler 没有返回视图名时，根据请求生成默认的视图名
    this.initRequestToViewNameTranslator(context);

    // 初始化视图解析器，根据视图名解析出具体的视图（如 JSP、Thymeleaf 模板等）
    this.initViewResolvers(context);

    // 初始化闪存管理器，用于在重定向时传递临时数据（Flash Attribute）
    this.initFlashMapManager(context);
}
```

### 三、HandlerMapping
以DispatcherServlet默认的`RequestMappingHandlerMapping`为例进行说明。

作用：解析 @RequestMapping 注解 及其派生注解，生成路径与`控制器方法（HandlerMethod）`的映射关系

```java
RequestMappingHandlerMapping handlerMapping = applicationContext.getBean(RequestMappingHandlerMapping.class);
// 获取所有请求路径与控制器方法的映射信息
Map<RequestMappingInfo, HandlerMethod> handlerMethods = handlerMapping.getHandlerMethods();
handlerMethods.forEach((key, value) -> {
    System.out.println(key + ": " + value);
});

// 根据请求路径获取对应的控制器方法 (包含拦截器)
HandlerExecutionChain chain = handlerMapping.getHandler(new MockHttpServletRequest("GET", "/hello1"));
System.out.println(chain);
```

```text
打印：
{GET [/hello1]}: com.summer.mvc.WebContainerDemo$MyController#hello1()
{POST [/hello2]}: com.summer.mvc.WebContainerDemo$MyController#hello2()
...
HandlerExecutionChain with [com.summer.mvc.WebContainerDemo$MyController#hello1()] and 0 interceptors
```

### 四、HandlerAdaptor
以DispatcherServlet默认的`RequestMappingHandlerAdaptor`为例讲解。

作用：其内部的`invokeHandlerMethod方法`可执行 `控制器方法（HandlerMethod）`

```java
// 使用ReuqestMappingHandlerAdaptor 执行控制器方法 (HandlerExecutionChain)
MyRequestMappingHandlerAdapter handlerAdapter = applicationContext.getBean(MyRequestMappingHandlerAdapter.class);
handlerAdapter.invokeHandlerMethod(
        new MockHttpServletRequest("GET", "/hello1"),
        new MockHttpServletResponse(),
        (HandlerMethod) chain.getHandler()
);
// 打印：hello1 handlerMethod execute!
```

### 五、解析器


#### 1 参数解析器

HandlerAdaptor和异常处理器会用到，用于解析方法参数为具体参数值（控制器方法和异常处理器的方法）


##### **常用参数解析器**
| 注解                | 解析器类                                                     | 作用                                                                                    |
| :------------------ | :----------------------------------------------------------- |:--------------------------------------------------------------------------------------|
| `@RequestParam`     | `RequestParamMethodArgumentResolver`                         | • 解析 URL 查询参数<br /> • 解析表单字段`application/x-www-form-urlencoded`（包括文件上传的MultipartFile） |
| `@PathVariable`     | `PathVariableMethodArgumentResolver`                         | 解析路径参数                                                                                |
| `@RequestHeader`    | `RequestHeaderMethodArgumentResolver`                        | 解析请求头中的参数                                                                             |
| `@CookieValue`      | `ServletCookieValueMethodArgumentResolver`                   | 从cookie中提取值                                                                           |
| `@RequestBody`      | `RequestResponseBodyMethodProcessor`                         | 使用 `HttpMessageConverter` 将请求体中的 JSON/XML 等转为对象                                       |
| `@ModelAttribute`   | `ServletModelAttributeMethodProcessor`                       | 将请求参数绑定到一个 Java 对象上（数据绑定与校验），**并将对象放入 Model 模型数据中**，视图渲染时可使用此模型数据                     |
| `@Value("${SPEL}")` | `ExpressionValueMethodArgumentResolver`                      | 注入${} 环境变量 或 #{} SPEL                                                                 |
| 缺省                | • 对象类型：`ModelAttributeMethodProcessor`<br /> • 基本类型: `RequestParamMethodArgumentResolver` | 解析缺省参数                                                                                |

> RequestParam、CookieValue等注解中的参数名、默认值 (defaultValue参数) 都可以通过 ${}环境变量、#{} SPEL 表达式获取

:::details HandlerMappingHendlerAdaptor中注册的所有参数解析器
```java
        // 所有参数解析器
        System.out.println(">>>>>>>>>>>>>>>>>>>>所有参数解析器:");
        handlerAdapter.getArgumentResolvers().forEach(System.out::println);
```

可以看当我们常用的RequestParamMethodArgumentResolver、PathVariableMethodArgumentResolver等。

```text :collapsed-lines=3
>>>>>>>>>>>>>>>>>>>>所有参数解析器:
org.springframework.web.method.annotation.RequestParamMethodArgumentResolver@47f08b81
org.springframework.web.method.annotation.RequestParamMapMethodArgumentResolver@b9dfc5a
org.springframework.web.servlet.mvc.method.annotation.PathVariableMethodArgumentResolver@2787de58
org.springframework.web.servlet.mvc.method.annotation.PathVariableMapMethodArgumentResolver@659a2455
org.springframework.web.servlet.mvc.method.annotation.MatrixVariableMethodArgumentResolver@267517e4
org.springframework.web.servlet.mvc.method.annotation.MatrixVariableMapMethodArgumentResolver@426e505c
org.springframework.web.servlet.mvc.method.annotation.ServletModelAttributeMethodProcessor@5b022357
org.springframework.web.servlet.mvc.method.annotation.RequestResponseBodyMethodProcessor@6f8e0cee
org.springframework.web.servlet.mvc.method.annotation.RequestPartMethodArgumentResolver@614aeccc
org.springframework.web.method.annotation.RequestHeaderMethodArgumentResolver@5116ac09
org.springframework.web.method.annotation.RequestHeaderMapMethodArgumentResolver@1bc425e7
org.springframework.web.servlet.mvc.method.annotation.ServletCookieValueMethodArgumentResolver@4b2a30d
org.springframework.web.method.annotation.ExpressionValueMethodArgumentResolver@322803db
org.springframework.web.servlet.mvc.method.annotation.SessionAttributeMethodArgumentResolver@56ba8773
org.springframework.web.servlet.mvc.method.annotation.RequestAttributeMethodArgumentResolver@6ceb7b5e
org.springframework.web.servlet.mvc.method.annotation.ServletRequestMethodArgumentResolver@7dd00705
org.springframework.web.servlet.mvc.method.annotation.ServletResponseMethodArgumentResolver@f14e5bf
org.springframework.web.servlet.mvc.method.annotation.HttpEntityMethodProcessor@d176a31
org.springframework.web.servlet.mvc.method.annotation.RedirectAttributesMethodArgumentResolver@3a91d146
org.springframework.web.method.annotation.ModelMethodProcessor@4784013e
org.springframework.web.method.annotation.MapMethodProcessor@6f952d6c
org.springframework.web.method.annotation.ErrorsMethodArgumentResolver@5965844d
org.springframework.web.method.annotation.SessionStatusMethodArgumentResolver@6d4a65c6
org.springframework.web.servlet.mvc.method.annotation.UriComponentsBuilderMethodArgumentResolver@aa004a0
org.springframework.web.servlet.mvc.method.annotation.PrincipalMethodArgumentResolver@4c98a6d5
org.springframework.web.method.annotation.RequestParamMethodArgumentResolver@392a04e7
org.springframework.web.servlet.mvc.method.annotation.ServletModelAttributeMethodProcessor@7f02251

```

:::

:::details 自定义参数解析器（以注册到HendlerAdaptor中为例）

`step1:` 继承HandlerMethodArgumentResolver：
```java
public class TokenArgumentResolver implements HandlerMethodArgumentResolver {
    @Override
    public boolean supportsParameter(MethodParameter parameter) {
        // 当前参数如果加了Token注解，则返回true，表示需要解析
        Token tokenAnnotation = parameter.getParameterAnnotation(Token.class);
        return tokenAnnotation != null;
    }

    @Override
    public Object resolveArgument(MethodParameter parameter, ModelAndViewContainer mavContainer, NativeWebRequest webRequest, WebDataBinderFactory binderFactory) throws Exception {
        String token = webRequest.getHeader("token");
        return token;
    }
}

```

`step2:` 注册到处理器适配器中：
demo示例中：
```java
        @Bean
        public MyRequestMappingHandlerAdapter requestMappingHandlerAdaptor() {
            MyRequestMappingHandlerAdapter handlerAdapter = new MyRequestMappingHandlerAdapter();
            // 注册自定义参数解析器
            handlerAdapter.setCustomArgumentResolvers(List.of(new TokenArgumentResolver()));
            return handlerAdapter;
        }
```

实际项目中（deepseek说的，我还没试过）：
```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        resolvers.add(new TokenArgumentResolver());
    }
}
```

:::

:::details 组合模式体现
- HandlerMappingHandlerAdaptor中通过一个组合器注册所有参数解析器，当解析方法参数时按顺序从此组合器中判断并获取符合要求的解析器；
- 缺省的原理：有两个`RequestParamMethodArgumentResolver`和两个`ServletModelAttributeMethodProcessor`，设置了允许缺省注解的解析器放到最后，解析器组合器中的所有解析器无法匹配时才回滚到这两个解析器。这两个解析器分别处理缺省的简单类型和复杂类型参数。

:::


#### 2 返回值解析器

##### **常用返回值解析器**

| 返回值类型 / 注解                                                | 处理器类                                                                      | 作用                                                                                                                              |
| :-------------------------------------------------------- | :------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------ |
| `ModelAndView`                                            | `ModelAndViewMethodReturnValueHandler`                                    | • 处理 `ModelAndView` 及其子类<br>• 将对象中的 **Model 数据** 和 **View 视图名** 设置到 `mavContainer`                                              |
| `Model` / `ModelMap`                                      | `ModelMethodProcessor`                                                    | • 将 `Model`/`ModelMap` 中的数据添加到 `mavContainer` 的 Model 中<br>• **视图名由 `RequestToViewNameTranslator` 隐式推导**                        |
| `View`                                                    | `ViewMethodReturnValueHandler`                                            | • 处理 `View` 接口实现类<br>• 将 View 对象直接设置到 `mavContainer`                                                                            |
| `ResponseBodyEmitter`                                     | `ResponseBodyEmitterReturnValueHandler`                                   | • 处理 `ResponseBodyEmitter` / `SseEmitter` 等<br>• 用于 **SSE 流式推送**                                                                |
| `StreamingResponseBody`                                   | `StreamingResponseBodyReturnValueHandler`                                 | • 处理 `StreamingResponseBody`<br>• 直接通过 `OutputStream` 写入响应流                                                                     |
| `HttpEntity` / `ResponseEntity`                           | `HttpEntityMethodProcessor`                                               | • 处理 `HttpEntity`、`ResponseEntity`<br>• 使用 `HttpMessageConverter` 写入响应体并处理响应头<br>• 设置 `requestHandled=true`，**跳过视图解析**          |
| `HttpHeaders`                                             | `HttpHeadersReturnValueHandler`                                           | • 处理 `HttpHeaders` 返回值<br>• **只设置响应头，不写入响应体**，标记请求已处理                                                                           |
| `Callable`                                                | `CallableMethodReturnValueHandler`                                        | • 处理 `Callable` 异步返回值<br>• 启动异步线程，等待 Callable 执行完成                                                                              |
| `DeferredResult` / `ListenableFuture` / `CompletionStage` | `DeferredResultMethodReturnValueHandler`                                  | • 处理 `DeferredResult` 等异步返回值<br>• 支持异步结果回调与超时处理                                                                                 |
| `WebAsyncTask`                                            | `AsyncTaskMethodReturnValueHandler`                                       | • 处理 `WebAsyncTask` 异步返回值<br>• 可指定自定义线程池与超时时间                                                                                   |
| `@ModelAttribute`                                         | `ServletModelAttributeMethodProcessor`<br>`(annotationNotRequired=false)` | • 处理标注了 `@ModelAttribute` 的方法返回值<br>• 将返回值作为**模型属性**放入 Model，属性名由注解指定或默认推导（类名首字母小写）<br>• 视图名隐式决定                                |
| `@ResponseBody` / `ProblemDetail`                         | `RequestResponseBodyMethodProcessor`                                      | • 使用 `HttpMessageConverter` 将返回值转为 JSON/XML 等写入**响应体**<br>• 设置 `requestHandled=true`，**跳过视图解析器**。Spring6还新增了`application/problem+json`格式的ProblemDetail返回值（见异常处理章节）                                |
| `String` / `void`                                         | `ViewNameMethodReturnValueHandler`                                        | • `String`：作为**逻辑视图名**设置到 `mavContainer`，支持 `redirect:` / `forward:` 前缀<br>• `void`：不设置视图名，由 `RequestToViewNameTranslator` 隐式推导 |
| `Map`                                                     | `MapMethodProcessor`                                                      | • 将 Map 中的键值对作为**模型属性**添加到 `mavContainer`<br>• 视图名隐式决定                                                                          |
| 自定义返回值                                                    | 用户自定义 `HandlerMethodReturnValueHandler`                                   | • 处理用户扩展的返回值类型                                                                                                                  |
| 非简单类型对象（如 `User`）缺省                                       | `ServletModelAttributeMethodProcessor`<br>`(annotationNotRequired=true)`  | • 将对象作为**模型属性**放入 Model（数据绑定与校验）<br>• 属性名默认**类名首字母小写**<br>• 视图名隐式决定                                                             |

> boolean、int、long 等非 String 简单类型 **默认无处理器可处理**，必须配合 @ResponseBody，否则启动就会抛出：IllegalArgumentException: Unknown return value type: xxx

:::details HandlerMappingHendlerAdaptor中注册的所有返回值解析器

```java
        System.out.println(">>>>>>>>>>>>>>>>>>>>所有返回值解析器:");
        handlerAdapter.getReturnValueHandlers().forEach(System.out::println);
```

```text
>>>>>>>>>>>>>>>>>>>>所有返回值解析器:
org.springframework.web.servlet.mvc.method.annotation.ModelAndViewMethodReturnValueHandler@4d8126f
org.springframework.web.method.annotation.ModelMethodProcessor@6d3c232f
org.springframework.web.servlet.mvc.method.annotation.ViewMethodReturnValueHandler@6b587673
org.springframework.web.servlet.mvc.method.annotation.ResponseBodyEmitterReturnValueHandler@1bcf67e8
org.springframework.web.servlet.mvc.method.annotation.StreamingResponseBodyReturnValueHandler@5f404594
org.springframework.web.servlet.mvc.method.annotation.HttpEntityMethodProcessor@53692008
org.springframework.web.servlet.mvc.method.annotation.HttpHeadersReturnValueHandler@7b2a3ff8
org.springframework.web.servlet.mvc.method.annotation.CallableMethodReturnValueHandler@1bbae752
org.springframework.web.servlet.mvc.method.annotation.DeferredResultMethodReturnValueHandler@460b6d54
org.springframework.web.servlet.mvc.method.annotation.AsyncTaskMethodReturnValueHandler@5cf87cfd
org.springframework.web.servlet.mvc.method.annotation.ServletModelAttributeMethodProcessor@76075d65
org.springframework.web.servlet.mvc.method.annotation.RequestResponseBodyMethodProcessor@3a4ba480
org.springframework.web.servlet.mvc.method.annotation.ViewNameMethodReturnValueHandler@27b71f50
org.springframework.web.method.annotation.MapMethodProcessor@383790cf
org.springframework.web.servlet.mvc.method.annotation.ServletModelAttributeMethodProcessor@74971ed9

```

:::


:::details 自定义返回值处理器

`step1:` HandlerMethodReturnValueHandler：
```java
public class YmlReturnValueResolver implements HandlerMethodReturnValueHandler {
    private final Yaml yaml = new Yaml();

    @Override
    public boolean supportsReturnType(MethodParameter returnType) {
        // 判断方法是否有@Yml注解
        return returnType.getMethodAnnotation(Yml.class) != null;
    }

    @Override
    public void handleReturnValue(Object returnValue,
                                  MethodParameter returnType,
                                  ModelAndViewContainer mavContainer,
                                  NativeWebRequest webRequest) throws Exception {

        // 标记请求已处理
        mavContainer.setRequestHandled(true);

        // 设置响应类型
        HttpServletResponse response = webRequest.getNativeResponse(HttpServletResponse.class);
        response.setContentType(MediaType.TEXT_PLAIN_VALUE);
        response.setCharacterEncoding(StandardCharsets.UTF_8.name());

        // 将对象转为YML格式并输出
        yaml.dump(returnValue, response.getWriter());
    }
}

```

`step2:` 注册到处理器适配器中：
```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addReturnValueHandlers(List<HandlerMethodReturnValueHandler> handlers) {
        // 添加YML返回值处理器（注意添加到列表最前面以确保优先级）
        handlers.add(0, new YmlReturnValueHandler());
    }
}
```

:::

:::details 如果返回值满足多个返回值解析器的条件，用哪个？

SpringMVC 按组合器中注册的列表顺序遍历，一旦某个处理器的 supportsReturnType 返回 true，立即使用，后面的处理器不再参与。因此排在前面的优先级更高。

| 场景                               | 优先处理器                                                 | 说明                                                                             |
| :------------------------------- | :---------------------------------------------------- | :----------------------------------------------------------------------------- |
| 方法返回 `String` 且带 `@ResponseBody` | `RequestResponseBodyMethodProcessor`（第 12 位）          | 因为排在 `ViewNameMethodReturnValueHandler`（第 13 位）**前面**，所以输出 JSON 文本，**不会**当成视图名 |
| 方法返回 `Map` 且带 `@ModelAttribute`  | `ServletModelAttributeMethodProcessor(false)`（第 11 位） | 因为排在 `MapMethodProcessor`（第 14 位）**前面**，优先按 `@ModelAttribute` 处理               |
| 方法返回 `User`（无注解）                 | `ServletModelAttributeMethodProcessor(true)`（第 16 位）  | 前面所有处理器都不匹配，最终由兜底处理器将其放入 Model                                                 |

:::

### 六、HttpMessageConverter

- 简介：`HttpMessageConverter`（消息转换器）的职责是在 HTTP 报文（请求体/响应体）与 Java 对象之间进行双向转换：

| 方向          | 说明                                                        |
| ----------- | --------------------------------------------------------- |
| **读** | 将 HTTP 请求体（如 JSON、XML、Form 表单等）解析为 Controller 方法的参数对象     |
| **写** | 将 Controller 方法的返回值（Java 对象）序列化为 HTTP 响应体（如 JSON、XML、文本等） |

- 步骤：它通过 canRead() / canWrite() 判断能否处理某种类型和媒体类型，再通过 read() / write() 执行具体的转换逻辑。

- 常见的内置实现包括：
  - `MappingJackson2HttpMessageConverter` — 处理 JSON
  - `MappingJackson2XmlHttpMessageConverter` — 处理 XML
  - `StringHttpMessageConverter` — 处理字符串
  - `ByteArrayHttpMessageConverter` — 处理二进制

:::tip  RequestResponseBodyMethodProcessor 参数/返回值解析器如何决定使用哪个HttpMessageConverter解析的？

在请求体解析中，按以下顺序优先级来判断使用哪个
1. 请求头：`Content-type`
2. 构造`RequestResponseBodyMethodProcessor` 时放入 `HttpMessageConverter` 的顺序，遍历他们，谁先canRead为true谁处理

在返回值解析中，按以下顺序优先级来判断使用哪个：
1. 响应头：`Content-type` (可以通过@RequestMapping(produces = "application/json")设置，但据kimi说要根据请求头Accept来协商确定最终设置的响应头Content-Type)
2. 请求头: `Accept` 
3. 构造`RequestResponseBodyMethodProcessor` 时放入 `HttpMessageConverter` 的顺序，谁先canWrite为true谁处理

:::

### 七、对象绑定与类型转换

#### 7.1 转换接口说明 
`底层第一套转换接口与实现：`
```mermaid
classDiagram

Formatter --|> Printer
Formatter --|> Parser

class Converters {
   Set~GenericConverter~
}
class Converter

class ConversionService
class FormattingConversionService

ConversionService <|-- FormattingConversionService
FormattingConversionService o-- Converters

Printer --> Adapter1
Adapter1 --> Converters
Parser --> Adapter2
Adapter2 --> Converters
Converter --> Adapter3
Adapter3 --> Converters

class Formatter <<interface>>
class Printer <<interface>>
class Parser <<interface>>
class Converter <<interface>>
class ConversionService <<interface>>
```

* Printer 把其它类型转为 String
* Parser 把 String 转为其它类型
* Formatter 综合 Printer 与 Parser 功能
* Converter 把类型 S 转为类型 T
* Printer、Parser、Converter 经过适配转换成 GenericConverter 放入 Converters 集合
* FormattingConversionService 利用其它们实现转换


`底层第二套转换接口：`

```mermaid
classDiagram

PropertyEditorRegistry o-- "多" PropertyEditor

class PropertyEditorRegistry <<interface>>
class PropertyEditor <<interface>>
```
* PropertyEditor 把 String 与其它类型相互转换
* PropertyEditorRegistry 可以注册多个 PropertyEditor 对象
* 与第一套接口直接可以通过 FormatterPropertyEditorAdapter 来进行适配



`高层接口与实现:`

```mermaid
classDiagram
TypeConverter <|-- SimpleTypeConverter
TypeConverter <|-- BeanWrapperImpl
TypeConverter <|-- DirectFieldAccessor
TypeConverter <|-- ServletRequestDataBinder

SimpleTypeConverter --> TypeConverterDelegate
BeanWrapperImpl --> TypeConverterDelegate
DirectFieldAccessor --> TypeConverterDelegate
ServletRequestDataBinder --> TypeConverterDelegate

TypeConverterDelegate --> ConversionService
TypeConverterDelegate --> PropertyEditorRegistry

<<interface>> TypeConverter
<<interface>> ConversionService
<<interface>> PropertyEditorRegistry
```

* 它们都实现了 TypeConverter 这个高层转换接口，在转换时，会用到 TypeConverter Delegate 委派ConversionService 与 PropertyEditorRegistry 真正执行转换（Facade 门面模式）
    * 首先看是否有自定义转换器, @InitBinder 添加的即属于这种 (用了适配器模式把 Formatter 转为需要的 PropertyEditor)
    * 再看有没有 ConversionService 转换
    * 再利用默认的 PropertyEditor 转换
    * 最后有一些特殊处理
* SimpleTypeConverter 仅做类型转换
* BeanWrapperImpl 为 bean 的属性赋值，当需要时做类型转换，走 Property
* DirectFieldAccessor 为 bean 的属性赋值，当需要时做类型转换，走 Field
* ServletRequestDataBinder 为 bean 的属性执行绑定，当需要时做类型转换，根据 directFieldAccess 选择走 Property 还是 Field，具备校验与获取校验结果功能


`使用示例:`

:::details SimpleTypeConvertor:

```java
public class SimpleConvertorTest {

    public static void main(String[] args) {
        SimpleTypeConverter converter = new SimpleTypeConverter();
        Integer integer = converter.convertIfNecessary("13", int.class);
        Date date = converter.convertIfNecessary("2020/01/01", Date.class);
        System.out.println("integer:" + integer);
        System.out.println("date:" + date);
    }
}

```

打印
```text
integer:13
date:Wed Jan 01 00:00:00 CST 2020
```

:::

:::details BeanWrapperImpl

```java
public class BeanWrapperImplTest {

    public static void main(String[] args) {
        BeanA beanA = new BeanA();
        BeanWrapperImpl beanWrapper = new BeanWrapperImpl(beanA);
        beanWrapper.setPropertyValue("a", "10");
        beanWrapper.setPropertyValue("b", "hello");
        beanWrapper.setPropertyValue("c", "2020/10/10");

        System.out.println(beanA);
    }

    public static class BeanA {
        private int a;
        private String b;
        private Date c;

        // getter and setter and toString
        // ......
    }
}
```

打印
```text
BeanA{a=10, b='hello', c=Sat Oct 10 00:00:00 CST 2020}
```

:::

:::details DirectFieldAccessor

```java
public class DirectFieldAccessorTest {

    public static void main(String[] args) {
        BeanA beanA = new BeanA();
        DirectFieldAccessor directFieldAccessor = new DirectFieldAccessor(beanA);
        directFieldAccessor.setPropertyValue("a", "10");
        directFieldAccessor.setPropertyValue("b", "hello");
        directFieldAccessor.setPropertyValue("c", "2020/10/10");

        System.out.println(beanA);
    }

    public static class BeanA {
        private int a;
        private String b;
        private Date c;

        // getter and setter and toString
        // ......
    }
}
```

打印
```text
BeanA{a=10, b='hello', c=Sat Oct 10 00:00:00 CST 2020}
```

:::

:::details DataBinder

```java
public class DataBinderTest {

    public static void main(String[] args) {
        BeanA beanA = new BeanA();
        DataBinder dataBinder = new DataBinder(beanA);
        dataBinder.initDirectFieldAccess(); // 默认走setter方法赋值，加上这行走field赋值
        MutablePropertyValues pvs = new MutablePropertyValues();

        pvs.add("a", "10");
        pvs.add("b", "hello");
        pvs.add("c", "2020/10/10");

        dataBinder.bind(pvs);
        System.out.println(beanA);
    }

    public static class BeanA {
        private int a;
        private String b;
        private Date c;

        @Override
        public String toString() {
            return "BeanA{" +
                    "a=" + a +
                    ", b='" + b + '\'' +
                    ", c=" + c +
                    '}';
        }
    }
}

```

打印
```text
BeanA{a=10, b='hello', c=Sat Oct 10 00:00:00 CST 2020}
```

:::

:::details ServletRequestDataBinder
`ServletRequestDataBinder` 是 `DataBinder` 的子类，工作在web环境下，可以将请求参数中的数据绑定到Java对象中。参数解析器 `ServletModelAttributeMethodProcessor` （解析@ModelAttribute注解）底层就是使用此类绑定的。
```java
package com.summer.mvc.convertor;

import org.springframework.mock.web.MockHttpServletRequest;
import org.springframework.web.bind.ServletRequestDataBinder;
import org.springframework.web.bind.ServletRequestParameterPropertyValues;

import java.util.Date;

public class ServletRequestDataBinderTest {

    public static void main(String[] args) {
        BeanA beanA = new BeanA();
        ServletRequestDataBinder dataBinder = new ServletRequestDataBinder(beanA);
        MockHttpServletRequest request = new MockHttpServletRequest();

        request.setParameter("a", "10");
        request.setParameter("b", "hello");
        request.setParameter("c", "2020/10/10");

        dataBinder.bind(new ServletRequestParameterPropertyValues(request));
        System.out.println(beanA);
    }

    public static class BeanA {
        private int a;
        private String b;
        private Date c;

        public int getA() {
            return a;
        }

        public void setA(int a) {
            this.a = a;
        }

        public String getB() {
            return b;
        }

        public void setB(String b) {
            this.b = b;
        }

        public Date getC() {
            return c;
        }

        public void setC(Date c) {
            this.c = c;
        }

        @Override
        public String toString() {
            return "BeanA{" +
                    "a=" + a +
                    ", b='" + b + '\'' +
                    ", c=" + c +
                    '}';
        }
    }
}


```

打印
```text
BeanA{a=10, b='hello', c=Sat Oct 10 00:00:00 CST 2020}
```

:::


#### 7.2 @InitBinder注解 (WebDataBinder)

##### 1. **作用**

`@InitBinder` 用于在 **Controller 层** 对 Web 数据绑定进行个性化配置；
它允许你：
- 自定义类型转换（底层是注册PropertyEditor）
- 字段预处理（如去空格、格式化）
- 绑定白名单/黑名单控制
- 注册自定义验证器

---

##### 2. **原理**

```text
请求参数 → WebDataBinder → 目标对象
              ↑
         @InitBinder 配置
```
- `step1.` 每个请求进入 Controller 方法前，Spring 会创建一个 WebDataBinder 实例
- `step2.` 如果 Controller 中存在 @InitBinder 方法，则先执行该方法提供的`WebDataBinder`配置 binder ，可注册编辑器、格式化器、校验器等
- `step3.` 配置后的 binder 负责将 HTTP 请求参数转换为方法参数所需的 Java 类型

---
##### 3. **注意事项**
- 默认仅对当前 Controller 生效；配合 @ControllerAdvice 可实现全局生效
- 可使用 Converter / Formatter 接口 + @WebMvcConfigurer 全局注册替代
- 仅对 @ModelAttribute 或 @RequestParam 等参数绑定生效，不影响 @RequestBody（他走的是 HttpMessageConverter）

---

##### 4. **使用场景**
:::details 常用场景以及代码示例
场景 1：参数格式化
- 字符串去重，空字符串自动转null
```java
@InitBinder
public void initBinder(WebDataBinder binder) {
  binder.registerCustomEditor(String.class, new StringTrimmerEditor(true)); // 构造参数 true 表示将空(或仅包括空格)字符串转换为 null
}
```
场景 2：自定义对象绑定规则

- 将请求中的日期字符串统一转为Date, 避免每个字段写 @DateTimeFormat（ `String` → `Date`）
```java
@ControllerAdvice
public class GlobalBindingConfig {

    @InitBinder
    public void initBinder(WebDataBinder binder) {
        SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        dateFormat.setLenient(false);
        binder.registerCustomEditor(Date.class, new CustomDateEditor(dateFormat, true));
    }
}
```
- 将请求中逗号分隔的字符串自动转为 `List<String>`
```java
@InitBinder
public void initBinder(WebDataBinder binder) {
    // 第二个参数指定只对指定参数名生效，如：/article?tags=java,spring,boot
    binder.registerCustomEditor(List.class, "tags", new PropertyEditorSupport() {
        @Override
        public void setAsText(String text) throws IllegalArgumentException {
            setValue(List.of(text.split(",")));
        }
    });
}
```

场景3 绑定白名单/黑名单控制
```java
@InitBinder
public void initBinder(WebDataBinder binder) {
  // 只允许绑定 username 和 email，其他字段忽略
  binder.setAllowedFields("username", "email");

  // 或者明确禁止某些字段
   binder.setDisallowedFields("id", "isAdmin");
}
```

场景4 参数校验器
```java 
@Controller
public class RegisterController {

    @InitBinder
    public void initBinder(WebDataBinder binder) {
        binder.addValidators(new UserPasswordValidator()); // 自定义校验器
    }

  static class UserPasswordValidator implements Validator {

    // 1. 判断该验证器支持哪种类型的对象
    @Override
    public boolean supports(Class<?> clazz) {
      // 返回 true 表示支持 User 类（及其子类）
      return User.class.isAssignableFrom(clazz);
    }

    // 2. 核心校验逻辑
    @Override
    public void validate(Object target, Errors errors) {
      User user = (User) target;
      String password = user.getPassword();

      // 校验规则1：密码不能为空
      if (password == null || password.isEmpty()) {
        errors.rejectValue("password", "password.empty", "密码不能为空");
        return; // 后续规则无需再执行
      }

      // 校验规则2：密码长度至少 6 位
      if (password.length() < 6) {
        errors.rejectValue("password", "password.length", "密码长度至少为 6 位");
      }

      // 校验规则3：必须包含至少一个数字
      if (!password.matches(".*\\d.*")) {
        errors.rejectValue("password", "password.digit", "密码必须包含至少一个数字");
      }
    }
  }
}

```

:::

:::tip 收集@InitBinder注解的时机
- RequestMappingHandlerAdapter 在初始化时收集并缓存@ControllerAdvice中被@InitBinder注解标注的方法
- 首次处理请求时会收集并缓存控制器中被@InitBinder注解标注的方法
:::

#### 7.3 ConversionService 体系

如果你想让自定义转换器全局生效，而不仅限于某个 Controller，并且希望它同时服务于 @Value、SpEL、@ConfigurationProperties 和 Web 绑定，应该通过 `FormattingConversionService体系` 来扩展。

1. **`FormattingConversionService`**

- 定位：类型转换与格式化系统的核心基类，定义了基本行为规范。
- 能力：提供了 addFormatterForFieldType（按类型添加格式化器）和 addFormatterForFieldAnnotation（按注解添加格式化器）等核心方法。它本身不预置任何转换器或格式化器，需要手动注册。

---

2. **`DefaultFormattingConversionService` (Spring基础版，非boot项目适用)**

- 定位：FormattingConversionService 的通用默认实现，适用于大多数 Spring 应用。
- 能力：

  - 自动注册 JSR-354（货币与金额）和 JSR-310（日期时间）的格式化器
  - 如果 classpath 存在 Joda-Time 库，会自动注册 Joda-Time 日期格式化器

- 支持的注解：

  - @DateTimeFormat — 日期时间格式化
  - @NumberFormat — 数字格式化

---

3. **`ApplicationConversionService` (SpringBoot增强版)**

- 定位：FormattingConversionService 的Spring Boot 专用增强版，为 Boot 应用提供最丰富的默认配置。
- 能力：

  - 包含 DefaultFormattingConversionService 的所有能力
  - 支持从容器中**自动发现并注册**所有 Converter、Formatter 等类型的 Bean
  - 额外增加了 Spring Boot 特有的类型转换支持，如 Period、Duration、DataSize 等

- 支持的注解：

  - @DateTimeFormat — 日期时间格式化
  - @NumberFormat — 数字格式化
  - @DurationUnit — 时长单位标注
  - @DataSizeUnit — 数据大小单位标注
  - @Delimiter — 集合元素分隔符声明


:::details 如何使用

一、实现WebMvcConfigurer接口使用

在 Spring MVC 中，通常不需要手动创建 DefaultFormattingConversionService 实例。框架会通过 FormattingConversionServiceFactoryBean 自动创建它。你只需要实现 WebMvcConfigurer 接口，在 addFormatters 方法中注册自定义转换器即可
```java
@Configuration
@EnableWebMvc // 启用 Spring MVC
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addFormatters(FormatterRegistry registry) {
        // 注册一个自定义的 Converter，例如将字符串 "1,2,3" 转为 List<Long>
        registry.addConverter(new Converter<String, List<Long>>() {
            @Override
            public List<Long> convert(String source) {
                return Arrays.stream(source.split(","))
                             .map(Long::parseLong)
                             .collect(Collectors.toList());
            }
        });
        
        // 也可以注册自定义的 Formatter
        // registry.addFormatter(new MyCustomFormatter());
    }
}
```

二、SpringBoot环境下自动注册转换器

Spring Boot 的 ApplicationConversionService 会自动发现并注册这个 Bean。
```java
@Component
public class StringToLocalDateConverter implements Converter<String, LocalDate> {

    private final DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");

    @Override
    public LocalDate convert(String source) {
        if (source == null || source.isEmpty()) {
            return null;
        }
        return LocalDate.parse(source, formatter);
    }
}
```
:::


### 八、控制器方法执行流程

#### 图示
```mermaid
classDiagram
class ServletInvocableHandlerMethod {
	+invokeAndHandle(ServletWebRequest,ModelAndViewContainer)
}
HandlerMethod <|-- ServletInvocableHandlerMethod
HandlerMethod o-- bean
HandlerMethod o-- method
ServletInvocableHandlerMethod o-- WebDataBinderFactory
ServletInvocableHandlerMethod o-- ParameterNameDiscoverer
ServletInvocableHandlerMethod o-- HandlerMethodArgumentResolverComposite
ServletInvocableHandlerMethod o-- HandlerMethodReturnValueHandlerComposite
```

HandlerMethod 需要

* bean 即是哪个 Controller
* method 即是 Controller 中的哪个方法

ServletInvocableHandlerMethod 需要

* WebDataBinderFactory 负责对象绑定、类型转换
* ParameterNameDiscoverer 负责参数名解析
* HandlerMethodArgumentResolverComposite 负责解析参数
* HandlerMethodReturnValueHandlerComposite 负责处理返回值


---


```mermaid
sequenceDiagram
    participant adapter as RequestMappingHandlerAdapter
    participant bf as WebDataBinderFactory
    participant mf as ModelFactory
    participant container as ModelAndViewContainer
    participant ihm as ServletInvocableHandlerMethod
    participant ar as ArgumentResolvers
    participant rh as ReturnValueHandlers

    adapter ->> +bf: 准备 @InitBinder
    bf -->> -adapter: 返回

    adapter ->> +mf: 准备 @ModelAttribute
    mf ->> +container: 添加 Model 数据
    container -->> -mf: 返回
    mf -->> -adapter: 返回

    adapter ->> +ihm: invokeAndHandle
    ihm ->> +ar: 获取 args
    ar ->> ar: 有的解析器涉及 RequestBodyAdvice
    ar ->> +container: 有的解析器涉及数据绑定生成模型数据
    container -->> -ar: 返回
    ar -->> -ihm: args

    ihm ->> ihm: method.invoke(bean,args) 得到 returnValue

    ihm ->> +rh: 处理 returnValue
    rh ->> rh: 有的处理器涉及 ResponseBodyAdvice
    rh ->> +container: 添加 Model 数据，处理视图名，是否渲染等
    container -->> -rh: 返回
    rh -->> -ihm: 返回

    ihm -->> -adapter: 返回

    adapter ->> +container: 获取 ModelAndView
    container -->> -adapter: 返回
```

:::details 原理

第一阶段：初始化数据绑定和模型准备（预处理）

RequestMappingHandlerAdapter 在真正调用控制器方法之前，需要完成两项重要的初始化工作：
1. 准备数据绑定器（ 可@InitBinder定制 ）
- 获取（或首次创建并缓存）WebDataBinderFactory工厂，并在处理参数时创建WebDataBinder实例
- 如果控制器中有@InitBinder注解标注的方法会执行其中的对WebDataBinder的定制逻辑，例如注册自定义的类型转换器、参数格式化或设置校验器等
- 完成后返回给 adapter，此时数据绑定器已就绪，后续参数解析将使用它

2. 准备初始模型数据 @ModelAttribute 方法

- 获取（或首次创建并缓存）ModelFactory 工厂，并在此过程中执行控制器中标注了 @ModelAttribute 的方法（包括@ControllerAdvice中的）。
- 将调用这些方法的返回的对象作为模型数据，添加到 ModelAndViewContainer（container）中，作为初始模型数据

> 也就是说加在方法上的@ModelAttribute注解是由RequestMappingHandlerAdapter在afterPropertiesSet时解析的，而不是参数解析器

第二阶段：调用目标控制器方法

核心方法：adapter.invokeHandlerMethod()

方法内部会创建ServletInvocableHandlerMethod对象，由它负责实际的反射调用 ( 代码示例 new ServletInvocableHandlerMethod(控制器方法, 参数解析器组合器, 返回值解析器组合器, ...) )
1. 解析方法参数（获取 args）
- ihm 向 HandlerMethodArgumentResolverComposite（ar）请求解析所有方法参数。
- ar 内部会遍历参数解析器，根据参数类型和注解（如 @RequestParam、@PathVariable、@RequestBody 等）逐一解析。
  - 部分解析器会涉及 `RequestBodyAdvice` 的处理，对请求体进行增强或自定义。
  - 部分解析器在解析过程中会向 container 中添加新的模型数据（例如 @ModelAttribute 参数或 @Valid 校验结果）。
- 所有参数解析完成后，ar 将解析得到的参数值数组（args）返回给 ihm。

2. 通过反射调用目标方法

- 使用上一步解析后的参数反射调用控制器方法，获取返回值。

3. 处理返回值（渲染准备）

- ihm 将返回值交给 HandlerMethodReturnValueHandlerComposite（rh）进行处理。
- rh 根据返回值类型和标注的注解（如 @ResponseBody、ModelAndView、String 视图名等）选择合适的处理器。
  - 部分处理器会涉及 `ResponseBodyAdvice`，对响应体进行增强或转换。
  - 处理器会根据需要向 container 中补充模型数据，或设置视图名称，甚至直接标记是否已处理渲染（例如，若返回值已经是 ResponseEntity 或使用 @ResponseBody，则直接标记请求已完成）。

- 处理完成后，rh 返回给 ihm。

4. 方法调用结束，返回给 adapter

- ihm 完成整个调用和返回值处理后，将控制权交还给 adapter。

第三阶段：获取最终结果（ModelAndView 构建）
adapter 在控制器方法执行完成后，需要从 container 中提取完整的 ModelAndView 对象（包含视图名称和所有模型数据），以便后续的视图渲染或响应输出。

- adapter 向 container 请求获取 ModelAndView 对象。
- container 根据之前积累的模型数据以及可能设置或默认的视图名称（若尚未确定），构建出最终的 ModelAndView 实例，并返回给 adapter。

此时，RequestMappingHandlerAdapter 完成了其全部职责，将 ModelAndView 或直接处理后的响应（如 @ResponseBody 已标记请求完成）交还给 DispatcherServlet 进行后续流程（视图渲染或响应输出）。


伪代码：

```java
protected ModelAndView invokeHandlerMethod(HttpServletRequest request,
        HttpServletResponse response, HandlerMethod handlerMethod) throws Exception {

    // 1. 包装原生请求
    ServletWebRequest webRequest = new ServletWebRequest(request, response);

    // 2. 解析 @InitBinder 方法，创建数据绑定工厂
    WebDataBinderFactory binderFactory = getDataBinderFactory(handlerMethod);

    // 3. 解析 @ModelAttribute 方法，初始化模型容器
    ModelFactory modelFactory = getModelFactory(handlerMethod, binderFactory);
    ModelAndViewContainer mavContainer = new ModelAndViewContainer();
    mavContainer.addAllAttributes(RequestContextUtils.getInputFlashMap(request));
    modelFactory.initModel(webRequest, mavContainer, binderFactory);
    // mavContainer 还会设置重定向等额外配置

    // 4. 创建 ServletInvocableHandlerMethod（基于已有的 HandlerMethod）
    // RequestMappingHandlerMapping 处理器映射器初始化时就找到了对应的 HandlerMethod，这个 HandlerMethod 里已经包含了 Spring 容器里的 Controller Bean 以及控制器方法
    ServletInvocableHandlerMethod invocableMethod = createInvocableHandlerMethod(handlerMethod);

    // 5. 注入参数解析器、返回值处理器、数据绑定工厂、参数名发现器
    // 这些组件是在 Adapter 初始化（afterPropertiesSet）时准备好的，这里只是引用
    invocableMethod.setHandlerMethodArgumentResolvers(this.argumentResolvers);
    invocableMethod.setHandlerMethodReturnValueHandlers(this.returnValueHandlers);
    invocableMethod.setDataBinderFactory(binderFactory);
    invocableMethod.setParameterNameDiscoverer(this.parameterNameDiscoverer);

    // 【可选】配置异步请求支持、注册拦截器等

    // 7. 执行控制器方法
    invocableMethod.invokeAndHandle(webRequest, mavContainer);

    // 8. 将 mavContainer 封装为 ModelAndView（如果请求已被处理如 @ResponseBody，返回 null）
    return getModelAndView(mavContainer, modelFactory, webRequest);
    
}
```

| 步骤                               | 作用                                                                                                                                                                                                                  |
| -------------------------------- |---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `getDataBinderFactory()`         | 扫描并缓存当前 Controller 中所有 `@InitBinder` 方法，用于后续自定义数据绑定                                                                                                                                                                 |
| `getModelFactory()`              | 扫描并缓存当前 Controller 中所有 `@ModelAttribute` 方法，在调用目标方法前先执行它们填充模型                                                                                                                                                       |
| `modelFactory.initModel()`       | 执行 `@ModelAttribute` 方法，将结果放入 `mavContainer`；同时合并 FlashMap 中的重定向参数                                                                                                                                                  |
| `createInvocableHandlerMethod()` | 内部就是 `new ServletInvocableHandlerMethod(handlerMethod)`，复用RequestMapping解析好的handlerMethod（RequestMappingHandlerMapping 处理器映射器初始化时就找到了对应的 HandlerMethod，这个 HandlerMethod 里已经包含了 Spring 容器里的 Controller Bean 及其控制器方法） |
| `getModelAndView()`              | 如果 `mavContainer.isRequestHandled() == true`（如 `@ResponseBody` 已直接写响应），返回 `null`；否则包装成 `ModelAndView`                                                                                                               |

:::

:::details @InitBinder以及@ModelAttribute功能解析时机
- RequestMappingHandlerAdaptor的成员变量中有initBinderAdviceCache、ModelAttributeAdviceCache，用于在 **初始化时** 缓存在 @ControllerAdvice中定义@InitBinder/@ModelAttribute方法（Method对象），从而实现在调用控制器方法时直接取缓存执行调用，而非重新反射调用。
- 而在Controller中定义的@InitBinder/@ModelAttribute方法（注意是加在方法而不是参数），则在执行相应控制器方法时才初始化并缓存到initBinderCache/ModelAttributeCache中。

两者皆使用了缓存来确保调用效率，只是初始化时机不同
:::


### 九、@ControllerAdvice

定义一个加了@ControllerAdvice的Bean，可对所有控制器方法做功能增强。


#### 9.1 @InitBinder
为所以控制器方法定义自定义类型转换器/字段处理/校验等参数绑定功能。

#### 9.2 @ModelAttribute
为所以控制器方法补充模型数据（初始化模型数据，如早期JSP时全局注入登录用户信息）。

- 加在方法上由RequestMappingHandlerAdaptor解析（具体是上述伪代码中的modelFactory.initModel），作用是在执行控制器方法前补充初始模型数据
- 加载方法参数上由ServletModelAttributeMethodProcessor解析器解析

#### 9.3 @ExceptionHandler
为所有控制器方法捕获异常（相当于为所有控制器方法环绕了try-catch，并定义catch逻辑）

#### 9.4 ResponseBodyAdvice

1. 作用：此接口用于增强@ResponseBody返回值
2. 执行时机：Controller 方法返回后，HttpMessageConverter 把返回值写入响应体之前执行
3. 应用场景：
  - 对返回值做统一处理
  - 响应体加密、签名
  - 敏感字段脱敏、字段过滤
  - 记录响应日志
  - 动态设置响应头

:::details 接口定义
```java
public interface ResponseBodyAdvice<T> {
    boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType);

    @Nullable
    T beforeBodyWrite(@Nullable T body, MethodParameter returnType, MediaType selectedContentType, Class<? extends HttpMessageConverter<?>> selectedConverterType, ServerHttpRequest request, ServerHttpResponse response);
}

```
:::

:::details 示例：统一包装JSON响应体
```java
@RestControllerAdvice
public class CommonResultAdvice implements ResponseBodyAdvice<Object> {

    /** 是否应用：这里只处理返回 String 的接口就跳过，简单演示返回所有 */
    @Override
    public boolean supports(MethodParameter returnType,
                            Class<? extends HttpMessageConverter<?>> converterType) {
        // 已经是 CommonResult 就不重复包装
      boolean isCommonRes = !CommonResult.class.isAssignableFrom(returnType.getParameterType());
        // Spring提供的AnnotationUtils.findAnnotation能找到方法、类上、继承注解等深度中的@ResponseBody注解
      boolean isFromResponseBody = AnnotationUtils.findAnnotation(returnType.getContainingClass(), ResponseBody.class);
      
      return isCommonRes && isFromResponseBody;
                 
    }

    @Override
    public Object beforeBodyWrite(Object body,
                                  MethodParameter returnType,
                                  MediaType selectedContentType,
                                  Class<? extends HttpMessageConverter<?>> selectedConverterType,
                                  ServerHttpRequest request,
                                  ServerHttpResponse response) {
        return CommonResult.success(body);
    }
}
```

:::

#### 9.5 RequestBodyAdvice

1. 作用：此接口用于增强@RequestBody参数 
2. 在请求体被 HttpMessageConverter 反序列化之前/之后拦截并修改请求数据。
3. 用途：
  - 统一解密：前端加密传输的数据，在反序列化前统一解密
  - 数据清洗：去除空格、过滤 XSS 脚本
  - 参数日志记录：统一记录请求体内容用于审计

:::details 接口定义
```java
public interface RequestBodyAdvice {
    boolean supports(MethodParameter methodParameter, Type targetType, Class<? extends HttpMessageConverter<?>> converterType);

    HttpInputMessage beforeBodyRead(HttpInputMessage inputMessage, MethodParameter parameter, Type targetType, Class<? extends HttpMessageConverter<?>> converterType) throws IOException;

    Object afterBodyRead(Object body, HttpInputMessage inputMessage, MethodParameter parameter, Type targetType, Class<? extends HttpMessageConverter<?>> converterType);

    @Nullable
    Object handleEmptyBody(@Nullable Object body, HttpInputMessage inputMessage, MethodParameter parameter, Type targetType, Class<? extends HttpMessageConverter<?>> converterType);
}

```

:::


> 在 Spring MVC 默认自动配置下，只有被 @ControllerAdvice 或 @RestControllerAdvice 标注的 Bean，才会被注册为全局的 RequestBodyAdvice / ResponseBodyAdvice。当请求体或响应体由 HttpMessageConverter 读写时，Spring 会调用这些 advice 的 supports 方法；只有 supports 返回 true，对应的增强方法（如 beforeBodyRead、afterBodyRead、beforeBodyWrite）才会执行。

#### 9.6 ResponseEntityExceptionHandler

`ResponseEntityExceptionHandler` 是 Spring MVC 提供的一个抽象基类，它内部用一个 @ExceptionHandler 方法统一接收一批 **Spring MVC 内部抛出的异常**：

```java title="ResponseEntityExceptionHandler源码" :collapsed-lines="10"
// ...import
public abstract class ResponseEntityExceptionHandler {
    @ExceptionHandler({
            HttpRequestMethodNotSupportedException.class,
            HttpMediaTypeNotSupportedException.class,
            HttpMediaTypeNotAcceptableException.class,
            MissingPathVariableException.class,
            MissingServletRequestParameterException.class,
            ServletRequestBindingException.class,
            ConversionNotSupportedException.class,
            TypeMismatchException.class,
            HttpMessageNotReadableException.class,
            HttpMessageNotWritableException.class,
            MethodArgumentNotValidException.class,
            MissingServletRequestPartException.class,
            BindException.class,
            NoHandlerFoundException.class,
            AsyncRequestTimeoutException.class
    })
    @Nullable
    public final ResponseEntity<Object> handleException(Exception ex, WebRequest request) throws Exception {
        HttpHeaders headers = new HttpHeaders();

        if (ex instanceof HttpRequestMethodNotSupportedException) {
            HttpStatus status = HttpStatus.METHOD_NOT_ALLOWED;
            return handleHttpRequestMethodNotSupported((HttpRequestMethodNotSupportedException) ex, headers, status, request);
        } else if (ex instanceof HttpMediaTypeNotSupportedException) {
            HttpStatus status = HttpStatus.UNSUPPORTED_MEDIA_TYPE;
            return handleHttpMediaTypeNotSupported((HttpMediaTypeNotSupportedException) ex, headers, status, request);
        } else if (ex instanceof HttpMediaTypeNotAcceptableException) {
            HttpStatus status = HttpStatus.NOT_ACCEPTABLE;
            return handleHttpMediaTypeNotAcceptable((HttpMediaTypeNotAcceptableException) ex, headers, status, request);
        } else if (ex instanceof MissingPathVariableException) {
            HttpStatus status = HttpStatus.INTERNAL_SERVER_ERROR;
            return handleMissingPathVariable((MissingPathVariableException) ex, headers, status, request);
        } else if (ex instanceof MissingServletRequestParameterException) {
            HttpStatus status = HttpStatus.BAD_REQUEST;
            return handleMissingServletRequestParameter((MissingServletRequestParameterException) ex, headers, status, request);
        } else if (ex instanceof ServletRequestBindingException) {
            HttpStatus status = HttpStatus.BAD_REQUEST;
            return handleServletRequestBindingException((ServletRequestBindingException) ex, headers, status, request);
        } else if (ex instanceof ConversionNotSupportedException) {
            HttpStatus status = HttpStatus.INTERNAL_SERVER_ERROR;
            return handleConversionNotSupported((ConversionNotSupportedException) ex, headers, status, request);
        } else if (ex instanceof TypeMismatchException) {
            HttpStatus status = HttpStatus.BAD_REQUEST;
            return handleTypeMismatch((TypeMismatchException) ex, headers, status, request);
        } else if (ex instanceof HttpMessageNotReadableException) {
            HttpStatus status = HttpStatus.BAD_REQUEST;
            return handleHttpMessageNotReadable((HttpMessageNotReadableException) ex, headers, status, request);
        } else if (ex instanceof HttpMessageNotWritableException) {
            HttpStatus status = HttpStatus.INTERNAL_SERVER_ERROR;
            return handleHttpMessageNotWritable((HttpMessageNotWritableException) ex, headers, status, request);
        } else if (ex instanceof MethodArgumentNotValidException) {
            HttpStatus status = HttpStatus.BAD_REQUEST;
            return handleMethodArgumentNotValid((MethodArgumentNotValidException) ex, headers, status, request);
        } else if (ex instanceof MissingServletRequestPartException) {
            HttpStatus status = HttpStatus.BAD_REQUEST;
            return handleMissingServletRequestPart((MissingServletRequestPartException) ex, headers, status, request);
        } else if (ex instanceof BindException) {
            HttpStatus status = HttpStatus.BAD_REQUEST;
            return handleBindException((BindException) ex, headers, status, request);
        } else if (ex instanceof NoHandlerFoundException) {
            HttpStatus status = HttpStatus.NOT_FOUND;
            return handleNoHandlerFoundException((NoHandlerFoundException) ex, headers, status, request);
        } else if (ex instanceof AsyncRequestTimeoutException) {
            HttpStatus status = HttpStatus.SERVICE_UNAVAILABLE;
            return handleAsyncRequestTimeoutException((AsyncRequestTimeoutException) ex, headers, status, request);
        } else {
            // Unknown exception, typically a wrapper with a common MVC exception as cause
            // (since @ExceptionHandler type declarations also match first-level causes):
            // We only deal with top-level MVC exceptions here, so let's rethrow the given
            // exception for further processing through the HandlerExceptionResolver chain.
            throw ex;
        }
    }
}    
```

##### 1. 默认不重写方法
```java
@ControllerAdvice
public class MyResponseEntityExceptionHandler extends ResponseEntityExceptionHandler {
}
```

会把异常信息统一转为`ResponseEntity`返回，也就是错误信息转为JSON响应体，其中Spring5和Spring6又有所区别（从以下的示例可以看出）：
:::details 示例1：处理请求方法不匹配异常
```java
@PostMapping("/users")
public User create(@RequestBody User user) { ... }
```
- -> 用GET方式请求 /users
- -> 抛 HttpRequestMethodNotSupportedException
- -> 走 handleHttpRequestMethodNotSupported


::: code-tabs

@tab spring6 响应
```plain 
// Spring6 返回 ”RFC 9457/ProblemDetail 风格“ 的body

HTTP/1.1 405 
Allow: POST
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Tue, 06 Oct 2026 11:17:35 GMT

{
  "type": "about:blank",
  "title": "Method Not Allowed",
  "status": 405,
  "detail": "Method 'GET' is not supported.",
  "instance": "/users"
}


```

@tab spring5 响应
```plain
HTTP/1.1 405 
Allow: POST
Content-Length: 0
Date: Tue, 06 Oct 2026 10:51:36 GMT

<Response body is empty>
```

:::

:::details 示例2：未传必要参数
```java
    @GetMapping("user")
    public Map<String, Object> getUser(@RequestParam("id") String id) {
        return Collections.emptyMap();
    }
```
- -> GET /user 但不带 id 参数
- -> 抛 MissingServletRequestParameterException
- -> 走 handleMissingServletRequestParameter ，HTTP响应：

::: code-tabs

@tab spring6 响应
```plain
HTTP/1.1 400 
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Tue, 06 Oct 2026 11:28:28 GMT
Connection: close

{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "Required parameter 'id' is not present.",
  "instance": "/user"
}
```

@tab spring5 响应
```plain
HTTP/1.1 400 
Content-Length: 0
Date: Tue, 06 Oct 2026 11:31:53 GMT
Connection: close

<Response body is empty>
```

:::

##### 2. 重写示例 （以Spring6为例）
Spring6+的 `ResponseEntityExceptionHandler` 默认返回ProblemDetail格式，以下两个重写示例则是对此格式进行增强。
:::details 1. 只重写createResponseEntity，则统一为定制内置异常
```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    // 6+ 提供的钩子：定制所有内置异常生成的 ProblemDetail
    @Override
    protected ResponseEntity<Object> createResponseEntity(
            @Nullable Object body, HttpHeaders headers, HttpStatusCode statusCode, WebRequest request) {

      if (body instanceof ProblemDetail pd) {
        pd.setProperty("traceId", MDC.get("traceId"));
      }
      return super.createResponseEntity(body, headers, statusCode, request);
    }
}
```
:::

:::details 2. 重写handleMethodArgumentNotValid，统一新增errors字段，用于校验失败说明
@Valid 校验失败抛出的 `MethodArgumentNotValidException` 以前可能需要配合@ExceptionHandler方法处理，但在Spring 6.1+ 中可通过以下方式即可准确描述异常，放到标准的errors字段中：
```java
@ControllerAdvice
public class MyResponseEntityExceptionHandler extends ResponseEntityExceptionHandler {
    @Nullable
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException ex, HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        // 1. 从异常中提取 Spring 自动生成的 ProblemDetail 作为基础
        ProblemDetail problemDetail = ex.getBody();

        // 2. 将 title 修改为期望的 "Validation failure"
        problemDetail.setTitle("Validation failure");

        // 3. 提取字段级校验错误，封装为期望的 errors 列表
        //    注意：Spring Boot 3.5 中 BindingResult 的错误被包装在 Error 类中
        //    因此需要通过 getFieldErrors() 获取原始 FieldError 列表
        List<Map<String, String>> errors = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(fieldError -> Map.of(
                        "name", fieldError.getField(),
                        "message", fieldError.getDefaultMessage()
                ))
                .collect(Collectors.toList());

        // 4. 将 errors 数组作为扩展属性写入 ProblemDetail
        //    setProperty 添加的属性会以顶层字段形式出现在 JSON 中
        problemDetail.setProperty("errors", errors);

        // 5. 返回包含自定义 ProblemDetail 的 ResponseEntity
        //    需要手动指定 Content-Type 为 application/problem+json
        return ResponseEntity
                .status(status)
                .header(HttpHeaders.CONTENT_TYPE, "application/problem+json")
                .body(problemDetail);
    }
}
```

响应：
```plain
HTTP/1.1 400 
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Thu, 08 Oct 2026 14:20:53 GMT
Connection: close

{
  "type": "about:blank",
  "title": "Validation failure",
  "status": 400,
  "detail": "Invalid request content.",
  "instance": "/users",
  "errors": [
    {
      "name": "name",
      "message": "name 不能为空"
    },
    {
      "name": "age",
      "message": "age 必须大于 0"
    },
    {
      "name": "email",
      "message": "email 格式不正确"
    }
  ]
}
```
:::


### 十. 异常处理

#### 10.1 SpringMVC默认异常处理机制
DispatcherServlet在执行控制器方法（doDispatch）出现异常时，会捕获执行过程中抛出的异常，遍历所有异常处理器并传给符合条件的异常处理器处理。

SpringMVC按异常处理解析器的顺序处理异常，当前解析器处理不了则寻找下一个，默认顺序为：
```text 
-> ExceptionHandlerExceptionResolver
-> ResponseStatusExceptionResolver
-> DefaultHandlerExceptionResolver
```
> SpringBoot中会加入一些处理

#### 10.2 ExceptionHandlerExceptionResolver 异常处理解析器

解析`@ExceptionHandler` 注解(Controller局部和@ControllerAdvice全局），把 Controller 抛出的异常映射到对应的异常处理方法。

- 可以把 @ExceptionHandler 方法当作 Controller 方法来写，它复用参数解析器和返回值解析器组件
- 上浮机制（继承异常）：当抛出的异常没有对应处理器时，会沿着继承异常链去匹配，直到匹配为止
- 下沉机制（嵌套异常）：当抛出的异常没有对应处理器时，会沿着异常链（cause）去匹配，直到匹配为止
- 先上浮后下沉

```java
@ExceptionHandler(XxxException.class)
public Xxx handlerXxxException(XxxException ex, args...) {
    // ...
}
```

:::details 支持Controller方法的参数与返回值解析
从以下示例可以看出：
- 支持解析 HttpServletRequest 参数
- 支持解析 请求参数
- 支持解析 请求头
- 支持解析 ResponseEntity 响应，@ResponseBody注解响应

```java
@ExceptionHandler(UserNotFoundException.class)
public ResponseEntity<CommonRes> handleUserNotFound(
        UserNotFoundException ex,
        HttpServletRequest request,
        @RequestParam(value = "account", required = false) String account, // 加required = false 避免报错
        @RequestHeader(value = "Token", required = false) String token) {
    System.out.println(request); // 请求上下文
    System.out.println(account); // 从请求参数获取
    System.out.println(token); // 从请求头获取
    // 这里可以像 Controller 一样自由决定返回 ResponseEntity 还是加@ResponseBody自动转换
    return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .header("X-Error-Handler", "UserNotFoundHandler")
            .body(new CommonRes(404, "找不到用户"));
}
```

> 注意：
> 1. 虽说共用adaptor的参数与返回值解析器，但是它不经过拦截器链，也不进行数据校验，是纯粹的方法调用与视图/数据渲染。
> 2. @RequestBody读取请求体问题：虽然语法上你可以写 @RequestBody，但在 @ExceptionHandler 中使用它非常容易踩坑。 原因：Servlet 的 HttpServletRequest.getInputStream () 只能被读取一次。 如果你的 Controller 方法使用了 @RequestBody，Spring 在调用 Controller 方法之前，就已经把请求体（JSON）读取并反序列化成对象了。流已经关闭。 此时如果 Controller 抛出了异常，进入 @ExceptionHandler 时，你如果再次使用 @RequestBody，Spring 会尝试去读取流，但流已经空了，结果就会抛出 HttpMessageNotReadableException（Required request body is missing）。

:::


:::details 异常上浮机制验证
```java
    // 父异常
    public static class ParentException extends RuntimeException {
        public ParentException(String message) {
            super(message);
        }
    }

    // 子异常
    public static class ChildException extends ParentException {
        public ChildException(String message) {
            super(message);
        }
    }

    // 孙异常
    public static class GrandChildException extends ChildException {
        public GrandChildException(String message) {
            super(message);
        }
    }

    /** 处理父异常 ParentException */
    @ExceptionHandler(ParentException.class)
    public ResponseEntity<Map<String, Object>> handleParent(ParentException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body(Map.of(
                        "handler", "handleParent",
                        "exceptionType", ex.getClass().getSimpleName(),
                        "message", ex.getMessage()
                ));
    }

    /** 处理子异常 ChildException（比 ParentException 更具体） */
    @ExceptionHandler(ChildException.class)
    public ResponseEntity<Map<String, Object>> handleChild(ChildException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body(Map.of(
                        "handler", "handleChild",
                        "exceptionType", ex.getClass().getSimpleName(),
                        "message", ex.getMessage()
                ));
    }

    /** 抛出父异常 */
    @GetMapping("/test/inherit/parent")
    public Map<String, Object> testParent() {
        throw new ParentException("父类异常");
    }

    /** 抛出子异常 */
    @GetMapping("/test/inherit/child")
    public Map<String, Object> testChild() {
        throw new ChildException("子类异常");
    }

    /** 抛出孙异常 */
    @GetMapping("/test/inherit/grandchild")
    public Map<String, Object> testGrandChild() {
        throw new GrandChildException("孙类异常");
    }

```


请求与响应验证：
```http
### 请求1
GET http://localhost:8082/test/inherit/parent

### 响应体1
{
  "exceptionType": "ParentException",
  "handler": "handleParent",
  "message": "父类异常"
}

### 请求体2
GET http://localhost:8082/test/inherit/child

### 响体2
{
  "exceptionType": "ChildException",
  "handler": "handleChild",
  "message": "子类异常"
}

### 请求3
GET http://localhost:8082/test/inherit/grandchild

### 响应体3
{
  "exceptionType": "GrandChildException",
  "handler": "handleChild",
  "message": "孙类异常"     
}
```
:::

:::details 异常下沉机制验证
异常处理器定义：
```java
@ExceptionHandler(IOException.class)
public ResponseEntity<Map<String, Object>> handleIOException(IOException ex, HttpServletRequest request) {
  return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
          .body(Map.of(
                  "handler", "handleIOException",
                  "URI", request.getRequestURI(),
                  "exceptionType", ex.getClass().getSimpleName(),
                  "exceptionMessage", ex.getMessage(),
                  "causeType", ex.getCause() != null ? ex.getCause().getClass().getSimpleName() : "无",
                  "causeMessage", ex.getCause() != null ? ex.getCause().getMessage() : "无")
          );
}
@ExceptionHandler(IllegalStateException.class)
public ResponseEntity<Map<String, Object>> handleIllegalStateException(IllegalStateException ex, HttpServletRequest request) {
  return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
          .body(Map.of(
                  "handler", "handleIllegalStateException",
                  "URI", request.getRequestURI(),
                  "exceptionType", ex.getClass().getSimpleName(),
                  "exceptionMessage", ex.getMessage(),
                  "causeType", ex.getCause() != null ? ex.getCause().getClass().getSimpleName() : "无",
                  "causeMessage", ex.getCause() != null ? ex.getCause().getMessage() : "无")
          );
}

/** 场景1：直接抛出顶层异常（IOException） */
@GetMapping("/test/top-level")
public Map<String, Object> testTopLevel() throws IOException {
  throw new IOException("顶层 IOException");
}

/** 场景2：嵌套异常 - IOException 被包装在 IllegalStateException 中 */
@GetMapping("/test/nested")
public Map<String, Object> testNested() {
  throw new IllegalStateException("包装异常 IllegalStateException", new IOException("嵌套的 IOException"));
}

/** 场景3：嵌套异常 - 三层嵌套 */
@GetMapping("/test/deep-nested")
public Map<String, Object> testDeepNested() {
  throw new RuntimeException("直接原因 RuntimeException",
          new IllegalStateException("间接原因 IllegalStateException",
                  new IOException("根本原因 IOException")));
}
```

请求与响应验证：
```http
### 请求1
GET http://localhost:8082/test/top-level

### 响应体1
{
  "handler": "handleIOException",
  "URI": "/test/top-level",
  "causeType": "无",
  "exceptionType": "IOException",
  "causeMessage": "无",
  "exceptionMessage": "顶层 IOException"
}

### 请求2
GET http://localhost:8082/test/nested

### 响应体2
{
  "handler": "handleIllegalStateException",
  "URI": "/test/nested",
  "causeType": "IOException",
  "exceptionType": "IllegalStateException",
  "causeMessage": "嵌套的 IOException",
  "exceptionMessage": "包装异常 IllegalStateException"
}

### 请求3
GET http://localhost:8082/test/deep-nested

### 响应体3
{
  "handler": "handleIllegalStateException",
  "URI": "/test/deep-nested",
  "causeType": "IOException",
  "exceptionType": "IllegalStateException",
  "causeMessage": "根本原因 IOException",
  "exceptionMessage": "间接原因 IllegalStateException"
}
```

:::


#### 10.3 **ResponseStatusExceptionResolver**

- 作用：把异常转成 **HTTP 状态码** + **错误原因** 返回给客户端
- 匹配机制： 当抛出`@ResponseStatus`标注的异常、抛出`ResponseStatusException`异常时匹配

::: code-tabs
@tab 自定义异常+@ResponseStatus
```java
@ResponseStatus(code = HttpStatus.NOT_FOUND, reason = "用户不存在")
class UserNotFoundException extends RuntimeException {
}

@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id) {
  if (id == 1) {
    throw new UserNotFoundException();
  }
  return new User(id, "Tom");
}
```

@tab 直接抛 ResponseStatusException
```java
@GetMapping("/orders/{id}")
public Order getOrder(@PathVariable Long id) {
  if (id <= 0) {
    throw new ResponseStatusException(
            HttpStatus.BAD_REQUEST, "订单ID不合法"
    );
  }
  return new Order(id);
}
```
:::

:::tip ResponseStatusExceptionResolver处理器原理

通过`Servlet规范`中HttpServletResponse的sendError方法交给Servlet容器（tomcat）的 错误处理机制 处理。
*[错误处理机制]: 后续章节介绍

:::

#### 10.4 DefaultHandlerExceptionResolver

- 作用：处理 **Spring MVC 内置的标准异常**，把它们映射成对应的 HTTP 状态码
- 设置状态码，有些异常会设置额外响应头
- 常见内置异常：

| 内置异常                                  | HTTP 状态码                |
| :---------------------------------------- | :------------------------- |
| `HttpRequestMethodNotSupportedException`  | 405 Method Not Allowed     |
| `HttpMediaTypeNotSupportedException`      | 415 Unsupported Media Type |
| `HttpMediaTypeNotAcceptableException`     | 406 Not Acceptable         |
| `MissingServletRequestParameterException` | 400 Bad Request            |
| `ServletRequestBindingException`          | 400 Bad Request            |
| `TypeMismatchException`                   | 400 Bad Request            |
| `HttpMessageNotReadableException`         | 400 Bad Request            |
| `HttpMessageNotWritableException`         | 500 Internal Server Error  |
| `MethodArgumentNotValidException`         | 400 Bad Request            |
| `MissingPathVariableException`            | 500 Internal Server Error  |
| `NoHandlerFoundException`                 | 404 Not Found              |
| `AsyncRequestTimeoutException`            | 503 Service Unavailable    |

:::details 示例1：请求方式不匹配

接口：
```java
@PostMapping("/users")
public User create(@RequestBody User user) { ... }
```
流程：
```text
→ 用 GET 请求 /users
→ 与注解不匹配，`RequestMappingHandlerMapping` 抛 `HttpRequestMethodNotSupportedException`
→ DefaultHandlerExceptionResolver 异常处理器捕获，设置响应状态码405，响应头Allow: POST
→ 返回空 ModelAndView，不写响应体
→ 客户端看到 405（响应体通常由 Tomcat 默认错误页提供）
```

响应：
```plain
HTTP/1.1 405 
Allow: POST
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 06 Oct 2026 10:32:54 GMT

{
  "timestamp": "2026-10-06T10:32:54.877+00:00",
  "status": 405,
  "error": "Method Not Allowed",
  "path": "/users"
}
```

:::

:::details 示例2：未传必要参数

接口：
```java
@GetMapping("/users")
public User getUser(@RequestParam Long id) { ... }
```
流程：
```text
→ 请求 /users 不带 id
→ 未传必要参数 `RequestMappingHandlerMapping` 抛 `MissingServletRequestParameterException`
→ DefaultHandlerExceptionResolver 异常处理器捕获，设置响应状态码400
→ 返回空 ModelAndView，不写响应体
→ 客户端看到 400（响应体通常由 Tomcat 默认错误页提供）
```

:::

#### 10.5 RFC 9457/ProblemDetail 异常风格

RFC 9457（前身是 RFC 7807）定义了 HTTP API 错误响应的标准格式。核心思想：
当 API 出错时，不只返回状态码和自由文本，而是返回**结构化的 JSON 文档**，
让客户端能**机器可读**地理解发生了什么、如何处理。

##### 标准字段：

| 字段 | 含义 |
|---|---|
| `type` | 问题类型的 URI 标识符（通常指向解释文档），默认 `about:blank` |
| `title` | 简短的、人类可读的概括（通常不随实例变化） |
| `status` | HTTP 状态码（如 400、404） |
| `detail` | 针对本次错误的具体说明 |
| `instance` | 指向该具体错误实例的 URI，便于排查日志 |
| `cause` | 错误链 / 根因 *(RFC 9457 新增)*|
| `traceId` | 追踪 ID *(RFC 9457 新增)*|
| `errors` | 字段级校验错误列表 *(RFC 9457 新增)*|

##### 示例:

```plain
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json

{
"type": "https://example.com/probs/out-of-credit",
"title": "You do not have enough credit.",
"status": 403,
"detail": "Your current balance is 30, but the cost is 50.",
"instance": "/account/12345/transactions",
"traceId": "b3f6c7d2-8a1e-4c5b",
"balance": 30,
"accounts": ["/account/12345", "/account/67890"]
}

要点：
1. Content-Type 用 application/problem+json（或 +xml），客户端可据此识别响应类型；
2. balance、accounts 为自定义扩展字段，规范允许；
3. type 的 URI 通常指向一个静态 HTML 页面，解释该类错误的原因及应对方法——适合机器（按 type 分流逻辑），也适合人（点开看文档）。

```

##### Spring Boot 3 支持

| 类 / 接口                                                                                 | 作用                                                                              |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `org.springframework.http.ProblemDetail`                                               | RFC 9457 错误体的封装类，`type/title/status/detail/instance` 均有 getter/setter，支持自定义扩展属性 |
| `org.springframework.web.ErrorResponse`                                                | 异常接口，实现它的异常可自动转换成 ProblemDetail（内置多个异常已实现，如 `MethodArgumentNotValidException`）  |
| `org.springframework.web.ErrorResponseException`                                       | 可直接抛出的通用异常，构造时传入 ProblemDetail                                                  |
| `ResponseEntityExceptionHandler` | `@ControllerAdvice` 基类，把 Spring MVC 内置异常统一转成 ProblemDetail，见上章节                     |


用法示例：

:::details 1. MVC内部异常启用problemdetail风格
```yml
spring:
  mvc:
    problemdetails:
      enabled: false
```

此配置控制 Spring Boot 是否自动注册一个 `ProblemDetailsExceptionHandler`（`ResponseEntityExceptionHandler`  子类），其源码：
```java
@ControllerAdvice
class ProblemDetailsExceptionHandler extends ResponseEntityExceptionHandler {

}
```
行为和9.6.1章节一模一样，即将Spring MVC 内置异常转换为标准的 application/problem+json 格式的响应体。


示例：
```java
@PostMapping("users")
public List<Map<String, Object>> userList(@Valid @RequestBody UserCreateRequest req) {
    return Collections.emptyList();
}

public record UserCreateRequest(
        @NotBlank(message = "name 不能为空") String name,
        @Email(message = "email 格式不正确") String email,
        @Min(value = 1, message = "age 必须大于 0") int age
) {}
```

访问：
```http request
POST http://localhost:8082/users
Content-Type: application/json

{"name":"","email":"not-an-email","age":0}

```

响应：
```plain
HTTP/1.1 400
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Thu, 08 Oct 2026 14:15:16 GMT
Connection: close

{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "Invalid request content.",
  "instance": "/users"
}
```

:::

:::details 2. 最简单的 @ExceptionHandler——直接返回 ProblemDetail
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ProblemDetail handleUserNotFound(UserNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.NOT_FOUND, ex.getMessage());
        pd.setTitle("User Not Found");
        pd.setType(URI.create("https://api.example.com/problems/user-not-found"));
        pd.setProperty("userId", ex.getUserId()); // 自定义扩展字段
        return pd;
    }
}


```

Spring 自动以 Content-Type: application/problem+json 输出：
```json
{
  "type": "https://api.example.com/problems/user-not-found",
  "title": "User Not Found",
  "status": 404,
  "detail": "user 42 does not exist",
  "userId": 42
}
```
为什么返回ProblemDetail能自动响应  application/problem+json 格式的body？

- Spring6中的返回值处理器`RequestResponseBodyMethodProcessor `新增了`ProblemDetail`返回值处理解析，只要返回类型只要是 `ProblemDetail`（或其子类），即使方法上没有 @ResponseBody，也会被它接管，按消息转换器序列化写入响应体。
- HttpEntityMethodProcessor 也有类似处理，所以 ResponseEntity\<ProblemDetail\> 也一样支持。
:::

:::details 3. 抛内置异常类，零配置转换
```java
throw new ResponseStatusException(HttpStatus.CONFLICT, "duplicate order");
```
Spring 会自动把它包装成 ProblemDetail 格式返回：

```plain
HTTP/1.1 409 
Content-Type: application/problem+json
Transfer-Encoding: chunked
Date: Thu, 08 Oct 2026 17:12:15 GMT

{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "detail": "duplicate order",
  "instance": "/user"
}
```
:::


## 十一. Tomcat 异常处理

### 11.1 Tomcat的默认异常处理机制
tomcat异常处理主要面向以下情况：

- 非控制器方法抛出的异常，如Filter过滤器
> 因为SpringMVC的异常处理机制必须经过DispatcherServlet

- 是控制器方法抛出的异常，但没有捕获处理，触发Tomcat的异常处理机制。
> 没有被ExceptionHandlerExceptionResolver、ResponseStatusExceptionResolver、DefaultHandlerExceptionResolver处理，异常被传到Tomcat

以下截图为Tomcat默认异常处理机制处理的处理：
![tomcat-default-error.png](tomcat-default-error.png)

### 11.2 覆盖Tomcat的异常处理机制

#### （1）sendError
#### （2）web.xml中定义 \<error-page\> 标签
当Tomcat捕获到异常时，会将异常信息放到HttpServletRequest域中：

性名	类型	说明
javax.servlet.error.status_code	Integer	错误的状态码（如500）
javax.servlet.error.exception_type	Class	异常的类型
javax.servlet.error.message	String	错误消息
javax.servlet.error.exception	Throwable	原始的异常对象本身
javax.servlet.error.request_uri	String	引发错误的请求URI
javax.servlet.error.servlet_name	String	发生错误的Servlet的逻辑名称

### 11.3 SpringBoot ErrorPageRegister

SpringBoot内嵌Tomcat时，提供了 `ErrorPageRegister`、 `ErrorPageRegisterBeanPostProcessor` 编程式定义Tomcat的`错误处理路径`。而其默认启用的`ErrorPageCustomizer`实现定义的错误处理路径为 **/error**。

<br>

也就是你定义的 /error 路径的页面或控制器方法，当触发Tomcat异常处理机制时会通过forward的方式转发到这个页面或控制器。

> 配置 `server.error.path=exception` 或 `error.path=exception` 可以将ErrorPageCustomizer的默认/error -> /exception。

### 11.4 SpringBoot BasicErrorController

SpringBoot默认注册了`BasicErrorController` Bean，其中定义了错误路径对应的处理：

```java
@Controller
@RequestMapping("${server.error.path:${error.path:/error}}")
public class BasicErrorController extends AbstractErrorController { 
    // 如果是浏览器访问错误则返回HTML
    @RequestMapping(produces = MediaType.TEXT_HTTP_VALUE)
    public ModelAndView errorHtml(...) {...}
    
    // 如果是接口访问错误则响应JSON
    public ResponseEntity<Map<String, Object>> error(...) {...}
}
```

平时访问SpringBoot后端时，访问不存在的路由响应的这个页面就是 BasicErrorController 提供的Tomcat异常处理页面。
![BasicErrorControllerErrorPage.png](BasicErrorControllerErrorPage.png)

> 如果不想让SpringBoot用 BasicErrorController 处理404，则需加入以下配置：
> ```yaml
> spring.mvc.throw-exception-if-no-handler-found=true
> ```
> 这样访问不到时由DispatchServlet抛出NoHandlerFoundException异常，由DefaultHandlerExceptionResolver 处理。