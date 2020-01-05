Rest (Representational State Transfer) api is an architectural style that defines a set of rules to create web services.

### Rest API Architectural Constraints

1. **Uniform Interface:** It is suggested that there should be a uniformed way to interact with users (web, mobile or other rest api). "Once a developer becomes familiar with one of APIs, he should be able to follow a similar approach for other resources"
2. **Client-Server:** Client and server must be separated and they should not be dependent on each other.
3. **Stateless:** This is inspired by HTTP. The server won't store anything about the request. It will treat every request as a new one. "No client context shall be stored on the server between requests. The client is responsible for managing the state of the application."
4. **Cacheable:** Caching will be applied to resources when applicable.
5. **Layered system:** Api can Layered. One layer just knows about its immediate layers like load balancer can be good example.
6. **Code on demand:** It is an optional feature. According to this, servers can also provide executable code to the client. 
 
