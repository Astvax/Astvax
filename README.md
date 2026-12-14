\<p align="center">   \<img src="assets/header.png" width="100%" alt="Astvax — C/C++ Developer"> \</p>

```cpp
#include <iostream>
#include <string>
#include <vector>

class Developer {
private:
    std::string name = "Albert";
    std::string nickname = "Astvax";
    std::string role = "Junior C/C++ Developer";

    std::vector<std::string> languages = {
        "C", "C++", "Python", "Swift"
    };

    std::vector<std::string> interests = {
        "Game Development",
        "2D Graphics",
        "Algorithms",
        "Low-level Programming"
    };

public:
    void introduce() {
        std::cout << "Hi! I'm " << name << " ("
                  << nickname << ")\n";

        std::cout << "I'm a " << role << ".\n";

        std::cout << "I enjoy building software from scratch, "
                  << "exploring how things work under the hood "
                  << "and learning new technologies.\n";
    }

    void currentGoals() {
        std::cout << "\n// Current goals:\n";
        std::cout << "- Improve my C++ skills\n";
        std::cout << "- Build interesting projects\n";
        std::cout << "- Learn more about computer science\n";
        std::cout << "- Create something meaningful\n";
    }
};

int main() {
    Developer astvax;

    astvax.introduce();
    astvax.currentGoals();

    return 0;
}
```

---

### Contact

Telegram: [@Astvax](https://t.me/Astvax)

\<p align="center">
&#x20; \<i>Always learning. Always building.\</i>
\</p>
