# Lurkmore
api for Lurkmore.media uncensored version wiki 
# main
```cpp
#include "Lurkmore.h"
#include <iostream>

int main() {
   Lurkmore api;

    auto search = api.search("q").then([](json::value result) {
        std::cout << "Search results: " << result.serialize() << std::endl;
    });
    search.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```
