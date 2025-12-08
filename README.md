"# 8-ball" 
#include <iostream>
#include <cstdlib>

 

int main(){

  //your future is here
  std::cout << "MAGIC 8-BALL \n";

 

  srand(time(NULL));
  std::cout << std::rand() << "\n";
  std::cout << std::rand() << "\n";
  std::cout << std::rand() << "\n";

 

  srand(time(NULL));
  int answer = std::rand() % 10;
  std::cout << answer << "\n";

 

  if (answer == 0) {
    std::cout << "It is certain.";

  }else if (answer == 10){
    std::cout << "very doubtful.";

  }else if (answer == 9){
    std::cout << "Outlook not so good.";

  }else if (answer == 8){
    std::cout << "My sources say no.";

  }else if (answer == 7){
    std::cout << "My reply is no.";

  }else if (answer == 6){
    std::cout << "Don't count on it.";

  }else if (answer == 5){
    std::cout << "Concentrate and ask again.";

  }else if (answer == 4){
    std::cout << "As I see it, yes.";

  }else if (answer == 3){
    std::cout << "Most likely.";

  }else if (answer == 2){
    std::cout << "Signs point to yes.";

  }else if (answer == 1){
    std::cout << "Yes.";

  }
 
}
