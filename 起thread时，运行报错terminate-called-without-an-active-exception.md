# 起thread时，运行报错terminate called without an active exception

I am getting a C++ error with threading:
```
terminate called without an active exception
Aborted
```
How to reproduce that error:

```
 #include <iostream>
 #include <stdlib.h>
 #include <string>
 #include <thread>
 using namespace std;
 void task1(std::string msg){
   cout << "task1 says: " << msg;
 }
 int main() { 
   std::thread t1(task1, "hello"); 
   return 0;
 }
```
Compile and run:
```
el@defiant ~/foo4/39_threading $ g++ -o s s.cpp -pthread -std=c++11
el@defiant ~/foo4/39_threading $ ./s
terminate called without an active exception
Aborted (core dumped)
```
You get that error because you didn't join or detach your thread.

One way to fix it, join the thread like this:

```
#include <iostream>
#include <stdlib.h>
#include <string>
#include <thread>
using namespace std;
void task1(std::string msg){
  cout << "task1 says: " << msg;
}
int main() { 
  std::thread t1(task1, "hello"); 
  t1.join();
  return 0;
}
```
Then compile and run:
```
el@defiant ~/foo4/39_threading $ g++ -o s s.cpp -pthread -std=c++11
el@defiant ~/foo4/39_threading $ ./s
task1 says: hello
```
The other way to fix it, detach it like this:

```
#include <iostream>
#include <stdlib.h>
#include <string>
#include <unistd.h>
#include <thread>
using namespace std;
void task1(std::string msg){
  cout << "task1 says: " << msg;
}
int main() 
{ 
     {

        std::thread t1(task1, "hello"); 
        t1.detach();

     } //thread handle is destroyed here, as goes out of scope!

     usleep(1000000); //wait so that hello can be printed.
}
```
Compile and run:
```
el@defiant ~/foo4/39_threading $ g++ -o s s.cpp -pthread -std=c++11
el@defiant ~/foo4/39_threading $ ./s
task1 says: hello
```
Read up on detaching C++ threads and joining C++ threads.

 

总之，就是线程还在运行，主进程就退出导致了该错误。

原文链接：https://stackoverflow.com/questions/7381757/c-terminate-called-without-an-active-exception