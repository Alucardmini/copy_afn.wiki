Welcome to the copy_afn wiki!
**AFURLSessionManager.m**
创建url_session队列 单例串行； 队列中创建同步task。
url_session处理队列 并行。
url_session完成group 单例
AFURLSessionManagerTaskDelegate 注册了一堆countofbytes通知。
### ## # NSURLSessionTaskDelegate

- (void)URLSession:(__unused NSURLSession *)session task:(NSURLSessionTask *)task didCompleteWithError:(NSError *)error
  失败后在主队列开辟异步线程发送通知，传入userInfo
  成功后发送异步通知。
- NSURLSessionDataTaskDelegate
