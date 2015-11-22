Chapter 03, Sharing data between threads

# Chapter 03, Sharing data between threads
병행처리를 위해 Thread를 사용하는 것 중 가장 핵심이 되는 이점은 직접 쓰레드 사이에서 쉽게 데이터를 공유할 수 있다는 것입니다.
만약 쓰레드 사이에서 데이터를 공유하고 있다면, 어떤 쓰레드가 어떤 데이터의 비트를 접근할 수 있는지 그리고 어떻게 어느 업데이트들이   해당 데이터를 다루는 다른 쓰레드에게 알려줄지에 대한 규칙을 가져야 할 필요가 있습니다.
이번 챕터에서는 C++에서 쓰레드 사이의 안전한 데이터 공유와 일어날 수 있는 잠재적인 문제를 피하고, 이점을 최대화 할 수 있는 방안에    대해 이야기 하고자 합니다.

## 3.1 Problems with sharing data between threads
- 만약 모든 공유 데이터가 읽기 전용이라면 문제가 없지만, 데이터가 쓰레드 사이에서 공유되고 있고 하나이상의 쓰레드가 해당 데이터를    수정하려 한다면, 수 많은 잠재적인 위험이 존재하게 된다. 이 경우 모든것이 정상적으로 돌아갈 수 있도록 확인을 반드시 해야한다.
- 프로그래머들이 그들의 코드를 추론하는데 도움을 주는데 널리 사용되는 하나의 개념은 *invariants* 입니다.                             
    - 예를 들면 '이 변수는 리스트안에 있는 아이템의 갯수를 포함한다.'와 같이 특정 자료구조에 대한 항상 참 값을 나타내는 구문입니다.
    - 이러한 *invariants*들은 종종 업데이트 동안 특히 만약 해당 자료구조가 복잡하거나 업데이트가 하나 이상의 값을 수정을 요할 때     깨지게 됩니다.
- 다음 그림과 같이 double linked list를 생각해 봅시다.
    - 만약 한 노드 (A)의 next pointer 는 (B)이고, (B)의 previous pointer는 (A) 입니다.
    - 한 노드를 리스트에서 지우려면 서로의 노드에서 각 포인터를 업데이트 해야하고, 이 때 *invariant*가 깨지게 됩니다.
    - 그림 3.1에서는 다음과 같은 방법으로 리스트에서 한 엔트리를 삭제하는 법을 보여줍니다.
    ![Imgur](http://i.imgur.com/HkZGShX.png)

        1. 삭제할 노드를 선택합니다.(N)
        2. N 이전의 노드의 링크를 N 이후의 노드와 연결합니다.
        3. N 이후의 노드의 링크를 N 이전의 노드와 연결합니다.
        4. 노드 N을 삭제합니다.

    - 위에서 볼 수 있다시피 단계 b와 c사이에서 *broken invariant*가 되는 것을 볼 수 있습니다.
- 쓰레드 사이에서 수정중인 데이터를 공유할 때 가장 간단한 문제는 *broken invariant* 입니다.
    - 만약 한 쓰레드가 노드를 삭제중일 때 다른 쓰레드가 double linked list를읽으려고 하면, 해당 쓰레드는 부분적으로 제거된 노드를 볼 수 있을지도 모릅니다. (위 그림에서 b처럼)
- 이 *broken invariant*의 결과는 다양합니다.
    - 다른 쓰레드가 단지 list의 아이템을 그림에서 왼쪽부터 오른쪽으로 읽는다면, 삭제되고 있는 노드를 지나칠 수 있을지도 모릅니다.
    - 반면에 두 번째 쓰레드가 그림에서 가장 오른쪽에 있는 노드를 삭제하려고 하면, 아마 자료 구조의 충돌이 발생하고 프로그램이        비정상적으로 종료될 것입니다.
    - 결과가 무엇이든간에 병렬 코드의 가장 흔한 버그는 바로 *race condition* 입니다.

### 3.1.1. Race conditions
- 병행처리에서 *Race Condition*(경쟁조건)은 2개 이상의 각각 명령을 수행 중인 쓰레드에서 명령실행의 상대적인 순서에 의해 언제든지 발생할 수 있는 결과입니다.
	- 병행처리에 대해 이야기 할 때, *Race Condition*이란 용어는 보통 문제가 발생되는 *Race Condition*을 의미합니다.
	- *Race Condition* 중에서는 문제를 발생하지 않는 것도 있습니다.
	- C++ 표준에서는 *Data Race*라는 용어를 정의하는데, 이는 하나의 객체를 병행 처리를 하는 과정에서 발생하는 경우의 *Race Condition*을 이야기 합니다.
- 문제 있는 *Race Condition* 은 2개 이상의 구분되는 데이터를 수정을 요구하는 명령을 끝낼 때 대표적으로 발생합니다.
	- 위 그림 3.1의 예제처럼 두 Link Pointer가 예시가 됩니다.
	- 왜냐하면 명령은 반드시 데이터의 두부분을 접근해야 하고, 이는 반드시 분리된 명령에ㅔ서 수정되어야 하며, 다른 쓰레드는 그들 중 오직 하나의 명령어가 완료되었을 때만 자료구조에 접근할 수 있기 때문입니다.
	- 만약 수정들이 연속적인 CPU명령어에서 일어난다면, 실행 중에 문제를 찾는 경우는 매우 적을것이고, 심지어 자료구조는 다른 쓰레드에 의해 병행적으로 접근될 것입니다.
	- 시스템의 부하가 증가하면, 명령을 실행하는 횟수도 증가할 것이고, 문제가 있는 명령 순서의 발생도 또한 증가할 것입니다.
- 이는 대부분 피할 수 없는 문제이고, 이러한 문제들은 대부분 좋지 않는 시간대에 나타나곤 합니다.
	- 보통 *Race Condition*은 시간에 민감하기 때문에, 디버깅 동안에는 완전히 안보이는 경우도 있습니다.
	- 이는 디버거가 프로그램 실행 시간에 영향을 미치기 때문입니다. 아주 약간이라도.
- 만약 당신이 멀티쓰레드 프로그램을 작성하고 있다면, *Race Condition*은 쉽게 당신의 삶을 파멸 시킬 수 있습니다.
	- 병행처리를 사용하는 소프트웨어를 만드는 복잡함을 가장 잘 다루는 법 중 하나는 문제있는 *Race Condition*를 피하는 것입니다.

### 3.1.2 Avoiding problematic race conditions
- 문제 있는 *Race Condition*을 다룰 수 있는 몇가지 방법이 있습니다.
	- 가장 간단한 옵션은 자료구조에 보호 메커니즘을 추가하여, 오직 그 데이터를 수정하고 있는 쓰레드만 invariants가 붕괴된 중간단계의 상태를 볼 수 있게 하는 것입니다.
		- 해당 자료구조에 접근하고자 하는 다른 쓰레드의 관점에서 보면, 이러한 변경들은 시작되지 않았거나, 완료된 것처럼 보입니다.  
		- C++ 표준 라이브러리는 이러한 몇가지 메커니즘을 제공하며, 이번 챕터에서 설명할 것입니다.
	- 다른 옵션으로는 각각 invariants를 보존하고 있는 나눌 수 없는 일련의 변화로 수정이 되기 위해 자료구조의 디자인과 invariants를 변경하는 것입니다.
		- 이는 일반적으로 *lock-free programming*이라 불리며, 옿은 결과를 얻기는 어렵습니다.
		- 만약 이 레벨에서 일하고 있다면, 메모리 모델의 미묘한 차이와 쓰레드들이 잠재적으로 볼 수 있는 값들의 집합의 indetfying의 복잡함을 얻을 수 있을 것입니다.
		- 메모리 모델은 5장에서 다룰 것이며, lock-free programming은 7장에서 논의하겠습니다.
	- *Race Condition*을 다루는 다른 방법으로는 자료 구조의 갱신을 데이터베이스에서 수행하는 *transaction*처럼 다루는 것입니다.   
		- 요구된 일련의 데이터 수정들과 읽기는 transaction log에 저장되어 있고, 한 단계에 commit 됩니다.
		- 만약 다른 쓰레드에 의해 자료 구조가 수정이 되어서 commit이 수행될 수 없으면, transaction은 재시작하게 됩니다.
		- 이를 *software transaction memory (STM)*이라고 부르고, 현재까지 활발히 연구되고 있는 분야 중 하나입니다.
		- 이 책에서는 이를 다루진 않습니다. 왜냐면 C++에서는 STM을 직접 지원하지 않기 때문입니다.
		- 그러나 사적으로(privately) 무언가를 하고 한 단계에 commit하는 기본적인 아이디어는 내가 후에 다시 돌아올 것이다라는 것입니다.
	- C++ 표준에서 제공하는 가장 기본적인 공유데이터 보호 메커니즘은 *mutex*입니다. 우리는 이것을 가장 처음으로 다룰 것입니다.

## 3.2 Protecting shared data with mutexes
- 당신이 앞 섹션에서 보았던 linked list처럼 공유된 자료구조를 가지고 있고, 이것을 *Race Condition*과 계속해서 일어나는 잠재적인 *broken invariants*로부터 보호하고 싶다고 가정합시다.
- 그럼 만약 어떤 쓰레드들 중 하나가 코드를 실행하고 있고, 다른 쓸데드들은 첫번 째 쓰레드가 끝날 때까지 접근을 시도하는 *mutually exclusive(상호 배제)* 처럼 자료 구조에 접근하는 코드의 모든 부분에 표시할 수 있다면 좋지 않을까요?
	- 이것은 수정을 하고 있는 쓰레드를 제외하고는 쓰레드가 broken invariant를 보는 것은 실질적으로 불가능하게 합니다.
	- 근데, *mutex (mut*ual *ex*clusion)이라고 하는 Synchronization primitive(동기화 도구?)를 사용하면, 이것을 가능하게 할 수 있습니다.
	- 공유 데이터를 접근하기 전에, 해당 데이터와 연관된 mutex에 lock을 걸고, 처리가 끝났으면 mutex의 lock을 해제합니다.
	- 쓰레드 라이브러리는 이를 보장하고, 한 쓰레드가 특정 mutex에 lock을 걸었으면, 다른 쓰레드들은 해당 데이터에 lock을 걸었던 쓰레드가 unlock할 때 까지 lock을 하려고 시도할 것입니다.
	- 이는 모든 쓰레드가 어떤 broken invariants 없이 공유 데이터의 모순이 없음을 볼 수 있게 보장합니다.
 - Mutex는 보통 C++에서 자료 보호 메커니즘으로 사용되지만, 특별한 해결책은 아닙니다.
 	- 올바른 데이터를 보호하는 코드를 구조화 하는 것(3.2.2 절), 인터페이스에서 고유한 Race Condition을 회피하는 것(3.2.3 절)은 매우 중요합니다.
	- Mutex는 또한 *deadlock(교착상태)* 형성(3.2.4 절), 그리고 너무 많거나 너무 적은 데이터를 보호하는 것(3.2.8 절) 처럼 자기 자신이 문제가 될 수 있습니다.

### 3.2.1 Using mutexes in C++
- C++에서 ```std::mutex```를 이용하면 mutex를 만들 수 있습니다.
	- ```lock()``` 함수를 이용해서 mutex에 lock을 걸 수 있고, ```unlock()```을 이용해 lock을 해제할 수 있습니다.
		- 그러나 보통 member 함수를 직접 호출하여 사용하는 것은 추천하진 않습니다. 왜냐하면 이는 예외에 기인한 코드를 포함한 함수 바깥에 있는 모든 코드 경로에 ```unlock()```을 불러야 하는 것을 기억해야 함을 의미하기 때문입니다.
		- 대신에, 표준 C++ 라이브러리는 [RAII idiom](https://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization "Wikipedia RAII")을 위한 mutex를 구현해놓은 ```std::lock_guard``` 클래스 템플릿을 제공하며, 이것은 생성자로 mutex에 lock을 걸 수 있고, 소멸자로 unlock을 할 수 있습니다.
		- 이를 통해, lock이 걸린 mutex는 항상 정확하게 unlock이 됨을 보장할 수 있습니다.
	- 다음의 리스트는 ```std::lock_guard``` 사이에서 '''std::mutex```를 사용하면서 여러개의 쓰레드가 접근하는 리스트를 어떻게 보호하는지를 보여줍니다.

#### Listing 3.1 Protecting a list with a mutex
```
#include <list>
#include <mutex>
#include <algorithm>

std::list<int> some_list;
std::mutex som_mutex;

void add_to_list(int new_value)
{
	std::lock_guard<std::mutex> guard(some_mutex);
	some_list.push_back(new_value);
}
bool list_contains(int value_to_find)
{
	std::lock_guard<std::mutex> guard(some_mutex);
	return std::find(some_list.begin(), some_list.end(), value_to_find)
		!= some_list.end();
}
```
- ```std:::list<int> some_list``` : 전역 변수
- ```std::mutex some_mutex```는 ```std:::list<int> some_list```를 보호하는 전역 인스턴스
- ```add_to_list()```와 ```list_contains()```에서 ```std::lock_guard<std::mutex>```의 사용함은 이 함수들에서의 접근들은 상호배제 되었음을 의미 합니다.
- ```list_contains()```는 절대로 ```add_to_list()```가 수정하고 있는 리스트의 일부분을 볼 수 없습니다.

- 비록 이 전역변수의 사용이 적절할 때도 있지만, 대부분의 경우 전역변수로 사용하는 것 보다 class에 mutex와 보호된 데이터를 함께 그룹으로 지정하는 것이 일반적입니다.
	- 이는 객체 지향 설계 규칙의 표준 응용입니다.
		- 클래스에 데이터와 mutex를 넣어 서로 연관되어 있음을 명확하게 하고, 상관관계를 캡슐화를 하고 보호를 강화합니다.
	- 이 경우, ```add_list()```와 ```list_contains()``` 는 이 클래스의 멤버 함수가 될 것이며, mutex와 보호되는 데이터는 이 클래스의 ```private``` 멤버가 될 것입니다.
		- 이는 코드가 데이터에 접근하고 그러므로 어떤 코드가 mutex에 lock을 걸 피룡가 있는지 식별하는 것을 더 쉽게 해줍니다.
	- 만약 이 클래스의 모든 멤버 함수가 다른 어떤 데이터 멤버에 접근하기 전에 mutex에 lock을 걸고, 사용을 다 하여 unlock을 하면, 해당 데이터는 완벽하게 모든 코드로 부터 보호됩니다.
- 만약 한 멤버 함수가 보호된 데이터의 pointer나 reference를 리턴하면, 보호에 큰 구멍이 생기기 때문에, 멤버 함수가 오래된 방식으로 mutex에 모든 lock을 걸어도 소용이 없어집니다.
	- *해당 pointer나 reference에 접근하는 어떠한 코드들은 mutex에 lock을 걸지 않아도 보호된 데이터에 접근(잠재적으로 수정도)할 수 있습니다.*
	- 그러므로 mutex로 보호하는 데이터는 보호된 데이터에 접근하기 전에 mutex에 lock을 걸고, 어떠한 backdoor도 없을을 보장하기 위한 조심스러운 인터페이스 설계를 요구합니다.

### 3.2.2 Structuring code for protecting shared data
<<<<<<< HEAD
=======
- 위에서 보시다시피, mutex로 데이터를 보호하는 것은 모든 멤버 함수에 ```std::lock_guard``` 객체를 때려박는 것처럼 그렇게 쉬운 작업은 아닙니다.
	- 하나의 stray pointer와 reference 그리고 아무것도 아닌 것에 대한 보호를 포함해서요.
- 한 레벨에서 stray pointer 또는 reference를 찾는 것은 쉽습니다. 
	- 어떠한 멤버 함수도 보호되는 데이터의 pointer나 reference를 반환 값이나 인자로 보내지 않는이상, 해당 데이터는 안전합니다.
- pointer나 reference를 그들의 호출자에게 전달해주지 않는 멤버 함수를 검사하는 것 뿐만 아니라 당신의 제어 하에 있지 않은 함수에 pointer나 reference를 전달하는지 검사하는 것 또한 중요합니다.
	- 이는 매우 위험합니다. 이러한 함수들은 mutex의 보호 없이 추후에 사용될 수 있는 pointer나 reference를 저장할 수 있기 때문입니다.
	- 특히 이와 관련된 위험들은 다음의 리스트 처럼 함수 인자나 다른 방법을 통해 실행시간에 나올 수 있습니다.    

#### Listing 3.2 Accidentally passing out a reference to protected data	
``` 
class some_data
{
	int a;
	std::string b;
public:
	void do_something();
};

class data_wrapper
{
private:
	some_data data;
	std::mutex m;
public:
	template<typename Function>
	void process_data(Function func)
	{
		std::lock_guard<std::mutex> l(m);
		func(data);	// Pass "protected" data to user-supplied function
	}
};

some_data* unprotected;

void malicious_function(some_data& protected_data)
{
	unprotected=&protected_data;
}
	
data_wrapper x;

void foo()
{
	x.process_data(malicious_function); // Pass in a malicious function
	unprotected->do_something(); //Unprotected access to protected data 
}
```

- 이 예제에서 ```process_data``` 안에 있는 코드는 충분히 해가되지 않고, ```std::lock_guard```와 함께 보호됩니다.
	- 그러나 사용자가 지정한 함수 ```func```는 ```foo```가 ``` 보호를 우회하기 위해 ```malicious_function```을 통과할 수 있습니다.
	- 그 후에 ```do_something()```를 mutex의 lock 없이 부를 수 있게 됩니다.
- 근본적으로, 이 코드의 문제점은 해야 할 설정을 하지 않았다는 것입니다.
	- 상호 배제처럼 모든 자료구조에 접근하는 코드에 표시를 해야 합니다.
	- 이 예에서, ```foo()``` 안에 있는 ```unprotected->do_something()``` 이것을 하지 않았습니다.
	- 불행히도, 이 문제의 부분은 C++ 쓰레드 라이브러리가 도움을 줄 수 있는 내용이 아닙니다.
		- 따라서 프로그래머가 데이터를 보호하기 위해 올바른 mutex에 lock을 걸어야 합니다.
- 위에서 본 것처럼, 이러한 경우들을 해결하는데 도움이 될 수 있는 가이드 라인을 따르는 것이 좋습니다.
	- *함수로부터 반환되거나, 보이는 메모리 외부에 저장하거나, 사용자 지정 함수의 인자에 넘기는 것 등 lock의 범위 밖에 있는 보호되는 데이터의 pointer와 reference를 사용하지 말 것입니다.*
- 비록 이 경우는 공유 데이터를 보호하기 위해 mutex를 사용할 때 발생하는 흔한 실수이지만, 잠재적인 어려움에서 잠깐 벗어난 것에 불과합니다.
	- 다음 장에서 mutex를 보호하고 있음에도 여전히 *Race Condition*이 발생하는 경우에 대해 살펴볼 것입니다.
	
### 3.2.3 Spotting race conditions inherent in interfaces
- mutex나 다른 메커니즘을 사용하여 공유 데이터를 보호하기 때문에, 따로 Race Condition에 대한 보호를 할 필요는 없습니다.
	- 다만 여전히 적절한 데이터가 보호되고 있음을 보장해야 합니다.
- Double linked list에 대해 다시한번 생각해봅시다.
	- 한 쓰레드가 안전하게 node를 제거하기 위해, 세 노드에 대한 병행처리를 보장해야 할 필요가 있습니다.
		- 삭제되는 노드와 다른 쪽에 있는 노드들까지 말이죠.
		- 만약 각각의 노드들의 pointer 접근에 대한 보호를 했다면, mutex를 사용하지 않은 코드보다 더 나을 것이 없습니다.
			- 왜냐면 race condition이 계속 발생하기 때문이죠.
			- 각각의 독립적인 노드들은 독립적인 단계에서 보호가 필요한게 아니고 전제 삭제 명령에서 전체 자료구조에 필요하기 때문입니다.
			- 이 경우에서 가장 쉬운 해결방법은 **listing 3.1** 처럼 전체 list에 대한 하나의 mutex만 가지는 것입니다.
- list에 있는 독립적인 명령들은 안전하기 때문에, 숲 밖을 나가진 않아도 됩니다.
	- 하지만 정말로 단순한 인터페이스임에도 불구하고 여전히 race condtion을 얻게 될 수 있습니다.
- **listing 3.3**에서 보는 것 처럼 ```std::stack``` 컨테이너 어댑터와 같은 스택 자료구조가 있다고 가정해봅시다.
#### Listing 3.3 The interface to the ```std::stack``` container adapter
```
template<typename T, typename Container=std::deque<T> >
class stack
{
public:
	explicit stack(const Container&);
	explicit stack(Container&& = Container());
	template <class Alloc> explicit stack(const Alloc&);
	template <class Alloc> stack(const Container&, const Alloc&);
	template <class Alloc> stack(Container&&, const Alloc&);
	template <class Alloc> stack(stack&&, const Alloc&);
	
	bool empty() const;
	size_t size() const;
	T& top();
	T const& top() const;
	void push(T const&);
	void push(T&&);
	void pop();
	void swap(stack&&);
};
```

- 생성자와 ```swap()```는 잠시 제쳐두고,  ```std::stack```에 할 수 있는 5가지가 있습니다.
	- ```push()```를 이용해 새로운 요소를 스택에 추가할 수 있습니다.
	- ```pop()```을 이용해 요소를 스택에서 뺄 수 있습니다.
	- ```top()```을 이용해 스택의 가장 맨위에 있는 요소를 읽을 수 있습니다.
	- ```empty()```를 이용해 스택이 비었는지 확인할 수 있습니다.
	- ```size()```를 이용해 스택에 있는 요소의 갯수가 몇갠지 파악할 수 있습니다.
- 만약 ```top()```을 reference를 사용하는 것보다 복사된 값을 반환하기 위해 수정하고 (3.2.2절에 있는 가이드라인을 따른다면), mutex를 이용해 내부 데이터를 보호하고자 한다면,
		- 이 인터페이스는 여전히 본질적으로 race condition을 피할 수 없게 됩니다.
		- 이 문제는 mutex 기반의 구현에서 특별하지 않습니다. 이는 인터페이스 문제이므로, lock-free 구현에서 여전히 발생하는 race condition입니다.
	- 여기서의 문제는 ```empty()```와 ```size()```의 결과가 의존될 수 없다는 것입니다.
		- 비록 호출의 시간이 정확할 지라도, 그들이 반환되었어도, 다른 쓰레드들은 스택에 접근하는 것이 자유롭고
		 정보를 얻기위해  ```empty()```나 ```size()```를 호출한 쓰레드보다 먼저 ```push()```를 이용하여 새로운 요소를 삽입하거나, ```pop```을 이용하여 스택에서 요소를 뺄 수 있습니다.
	- 특정 부분에서 ```stack``` 인스턴스가 만약 공유되지 않는다면, 다음과 같이 ```empty()```를 호출하여 확인하는 것이 안전하고, 만약 스택이 비어있지 않다면 ```top()```을 호출합니다.
	```
	stack<int> s;
	if(!s.empty())
	{
		int const value = s.top();
		s.pop();
		do_something(value);
	}
	```  
	- 뿐만 아니라 싱글 쓰레드 코드에서도 안전합니다. 기대했던 것은 다음과 같습니다.
		- 빈 스택에 ```top()```을 호출하는 것은 정의되지 않은 행동입니다. 
		- 공유된 스택 객체에 사용할 시, *이 호출은 더이상 안전하지 않습니다.*
		  왜냐하면 ```empty()``` 호출과 ```top()```호출 사이에 마지막 요소를 제거했던 다른 쓰레드로부터 ```pop()```이 호출될 수 있기 때문입니다.
		- 그러므로 이는 클래식한 Race Condition이고, 스택 내용을 보호하기 위해 내부적으로 mutex를 사용하는 것은 이를 예방하지 못합니다.
			- 이는 인터페이스의 결과이기 때문입니다.
	- 이에 대한 해결책은 인터페이스를 바꾸는 것입니다. 그러나 어떻게 변화를 이끌찌에 대한 의문이 남아있습니다.
		- 가장 간단한 경우로는 ```top()```이 호출 될 때 스택에 아무런 요소가 없으면 예외로 던지는 것입니다.
		- 이것이 이 이슈에 대한 직접적인 해결책이지만, 이는 매우 귀찮은 프로그래밍을 하게 만듭니다.
			- 심지어 ```empty()```가 ```false```를 던져주었음에도 불구하고 예외를 잡아야 할 필요가 생겼기 때문입니다.
			- 이는 필연적으로 ```empty()``` 호출을 완전히 장황하게 만들어버립니다. 
	- 이전의 내용을 자세히 살펴보셨다면, 또 다른 잠재적인 race condition들이 있지만 여기서는 ```top()```호출과 ```pop()``` 호출에 대해서만 살펴보도록 하겠습니다.
		- 이전의 코드에서 두 쓰레드가 실행되고 있고, 두 쓰레드는 똑같은 스택 객체 ```s```를 가리킨다고 생각해봅시다.
			- 이는 특별한 상황이 아닙니다. 성능을 위해 쓰레드를 사용할 때, 다른 데이터들을 같은 코드 안에서 실행하기 위해 몇개의 쓰레드를 가지는 것이 꽤 일반적입니다.
			그리고 공유된 스택 객체는 쓰레드 사이에서 나눠진 일에 대해서는 이상적입니다.
		- 초기에 스택이 2개의 요소를 가지고 있다고 가정해봅시다. 그럼 두 쓰레드에 있는 ```empty()``` 와 ```top()``` 사이의 명령에 대해서 걱정할 필요도, 잠재적인 실행 패턴에 대해서 고려하지 않아도 됩니다.
			- 만약 스택이 내부적으로 mutex에 의해 보호된다면 한번에 한 쓰레드만 스택 멤버 함수를 실행시킬 수 있고, ```do_something()```이 병행 실행될 수 있는 동안 해당 호출은 보기좋게 상호배치 될 것입니다.
			- 가능한 실행에 대한 예제는 **table 3.1**과 같습니다.

#### Table 3.1 A possible ordering of operations on a stack from two threads
![Imgur](http://i.imgur.com/2eUjedZ.png)
			- 보시다시피 만약 이 쓰레드들만 실행되고 있다면, 스택을 수정하기 위해 ```top()```을 호출한 사이에는 아무것도 없습니다.
				- 그래서 같은 값을 가리키게 되겠죠.
			- 이 뿐만 아니라 ```top()```과 ```pop()```사이에서도요. 결과적으로 스택에 있는 두 값중 하나는 심지어 읽혀지지도 않고 사라질 것이고, 다른 하나는 2번 처리될 것입니다.
			- 이는 또다른 Race Condition은 아니지만 ```empty()```/```top()``` 경쟁에서 정의되지 않은 행동보다 더 방심할 순 없는 것입니다.
				- 실행 시점에서 잘못된 것은 명백히 아무것도 없지만, 버그의 결과는 비록 그들이 ```do_something()```이 실제로 수행하는 것에 의존할 지라도 해당 이유로부터 멀리 제거될 것입니다.
	- 이것들은 인터페이스의 근본적인 변화를 부르며, 그 중 하나는 mutex의 보호 하에 있는 ```top()```과 ```pop()```을 결합시킨 것입니다.
	


# =============================================
1 차 날번역중입니다. 다시 고치겠습니다.
>>>>>>> 182de2c4030b50dccc63da72aa8a53d0e870503f

==========================
### 3.2.6 Flexible locking with std::unique_lock

- ```std::unique_lock``` 은 *invariants* 를 완화시켜 ```std::lock_guard``` 보다 조금 더 *flexibility* 한 기능을 제공합니다.
	- ```std::unique_lock``` 인스턴스는 mutex 소유권 이전을 허용해 *invariant* 를 완화 시킵니다.
- ```std::unique_lock``` 은 생성자에 두번째 인자로 ```std::adopt_lock``` 을 전달하면 lock 객체가 mutex 의 lock 을 관리합니다,
그리고 두번째 인자로 ```std::defer_lock``` 을 전달할 수 있는데 이는 mutex 를 unlocked 상태로 생성합니다.  
  - lock 을 획득하려면 ```std::unique_lock``` 객체( mutex 가 아닌 )의 ```lock()``` 을 호출하거나 ```std::unique_lock``` 객체를 ```std::lock()``` 에 인자로 전달함으로서 lock 을 획득할 수 있습니다.  


- Listing 3.6 의 ```std::lock_guard``` 와 ```std::adopt_lock``` 을 ```std::unique_lock``` 와 ```std::defer_lock``` 로 대체하면 Listing 3.9 와 같이 쉽게 쓰일 수 있습니다.
  - 이 두 코드는 같은 라인수를 가며, 본질적으로 동일합니다
- ```std::unique_lock``` 은 ```std::lock_guard``` 보다 더 많은 공간을 필요로 하고 부분적으로 보다 느립니다.
  - ```std::unique_lock``` 인스턴스는 mutex 의 소유권 정보를 저장하고, 업데이트 해야 합니다.


##### Listing 3.9 Using std::lock() and std::unique_lock in a swap operation
```c++
class some_big_object;
void swap(some_big_object& lhs,some_big_object& rhs);

class X
{
	private:
		some_big_object some_detail;
		std::mutex m;
	public:
		X(some_big_object const& sd):some_detail(sd){}

		friend void swap(X& lhs, X& rhs)
		{
			if(&lhs == &rhs)
				return;

			std::unique_lock<std::mutex> lock_a(lhs.m,std::defer_lock); /* (1) */
			std::unique_lock<std::mutex> lock_b(rhs.m,std::defer_lock); /* (1) */

			std::lock(lock_a,lock_b); /* (2) */
			swap(lhs.some_detail,rhs.some_detail);
		}
};
```

- Listing 3.9 에서, ```std::unique_lock``` 객체는 ```std::lock()``` 에 인자로 전달될 수 있습니다.
이는 ```std::unique_lock``` 가 ```lock()```, ```try_lock()``` 그리고 ```unlock()``` 멤버 함수를 지원하기 때문입니다.
	- mutex 하위의 멤버 함수들과 이름이 같은 이러한 멤버 함수들은 실질적으로 작업 수행과,
	```std::unique_lock``` 인스턴스 내부의 flag 를 바로 갱신합니다.
		- flag 는 현재 인스턴스의 mutex 소유 여부를 나타냅니다.
		- flag 는 소멸자에서 올바르게 ```unlock()``` 이 호출되는 것을 보장하기 위해 필수적입니다.  
	- 만약 인스턴스가 mutex 를 소유한다면, 소멸자는 ```unlcok()``` 을 반드시 호출해야 하고,
	만약 인스턴스가 mutex 를 소유하지 않으면, ```unlock()``` 을 호출해서는 안됩니다.
		- flag 는 ```owns_lock()``` 멤버 함수를 호출하여 조회할 수 있습니다.
		- flag 는 어딘가에 저장되어집니다.
	- 따라서, 일반적으로 ```std::unique_lock``` 객체의 크기는 ```std::lock_guard``` 객체보다 크며,
	```std::unique_lock``` 약간의 성능상 페널티가 생깁니다
		- ```std::lock_guard``` 가 아닌 ```std::unique_lock``` 을 사용시 flag 가 적절히 갱신되어야 하기 때문입니다.
	- 때문에 만약 ```std::lock_guard``` 가 당신의 *needs* 를 충분히 만족시킨다면,
	```std::lock_guard``` 를 먼저 써 보시길 권장합니다.  
		- ```std::unique_lock``` 의 이런 추가적인 *flexibility* 를 활용할 필요가 있기 때문에, *unique_lock* 이 유용한 상황이 존재합니다.

- 이 예제는 앞에서 이미 보았던 *deferred locking* 입니다; 또 다른 케이스는 lock 에 대한 소유권이 다른 scope 로 이동하는 예입니다.


### 3.2.7 Transferring mutex ownership between scopes

- ```std::unique_lock``` 인스턴스는 mutex 의 소유권을 인스턴스 사이에 이동을 통해 전달 가능합니다.
- 소유권 전달은 인스턴스의 리턴을 통해 자동적으로 전달되거나, 명시적으로 ```std::move()``` 함수 호출을 통해 이루어집니다.  
	- 기본적으로 이런 소유권 전달은 source 의 종류에 따라 정해집니다.
		1. *l-value*( 실제 값 또는 참조자 )
			- 변수로부터 소유권이 의도치 않게 전달 되는 것을 피하기 위해 명시적으로 소유권을 전달해야 합니다.
		2. *r-value*( 임시적인 값의 한종류 )
			- 자동적으로 소유권이 전달됩니다.


- ```std::unique_lock``` 은 이동가능하지만 복사 불가능한 타입 중 하나입니다.   
	- 부록 A 의 섹션 A.1.1 보면 에 더 많은 move semantic 에 대해 알 수 있습니다.  

- 이 ```std::unique_lock``` 의 사용 방법 중 하나는, 함수가 mutex 에 대한 lock 과 호출자에 대한 lock 의 소유권 이전을 허용하는 것 입니다,
그래서 호출자는 동일한 lock 의 보호아래 추가적인 작업 수행이 가능해집니다.  

- 아래의 코드는 이러한 예제 중 하나입니다. ```get_lock()``` 함수는 mutex 의 lock 을 획득 하고 호출자에게 lock 을 반환하기 전에 ```prepare_date()``` 를 수행합니다.


```c++
std::unique_lock<std::mutex> get_lock()
{
	extern std::mutex some_mutex;

	std::unique_lock<std::mutex> lk(some_mutex);
	prepare_data();

	return lk; /* (1) */
}
void process_data()
{
	std::unique_lock<std::mutex> lk(get_lock()); /* (1) */
	do_something();
}
```

- lk 는 함수안에서 *automatic* 변수로 선언되었기 때문에, 이것은 ```std:move()``` 없이 직접적으로 반환 가능합니다;
	- 컴파일러는 *move constructor* 호출을 담당합니다.


- ```process_data()``` 함수는 (2) 의 ```std::unique_lock``` 인스턴스가 소유하고 있던 소유권을 직접적으로 전달 받을 수 있습니다,
그리고 호출되는 ```do_somthing()``` 함수는 작업 시간 동안 다른 스레드로 인해 데이터가 변질 되지 않을 것이라고 신뢰 할 수 있습니다.
	- 전형적으로 이런 mutex 의 lock 획득 위치 선정 문제는,
	현재 프로그램의 상태 또는 ```std::unique_lock``` 객체를 반환하는 함수의 전달 인자에 따릅니다.
- lock의 소유권 획득에 관한 방법 중 하나는 *gateway class* 입니다.
	- *gateway class* 는 직접적으로 lock 을 리턴하지는 않지만,
	이 클래스의 멤버가 보호된 데이터로의 접근에 대한 lock 이 올바르다는 것을 보장합니다.
- 이 케이스에서, 데이터로의 모든 접근은 이 *gateway class* 를 통합니다.
	- 데이터에 접근하기를 원할 때,
	락을 걸 수 있는 *gateway class* ( 앞선 예제에서 get_lock() 과 같은 함수 ) 의 객체를 획득 합니다.
	그러면 *gateway* 객체의 멤버 함수를 통해 데이터에 접근할 수 있습니다.  
	- 작업이 끝나면, *gateway* 객체를 파괴하여,
	락을 해제하고, 다른 스레드가 보호 데이터에 접근을 할 수 있도록 해야 합니다.  
	- 이 *gateway* 객체는 이동가능하고 ( 때문에 함수에 의해 반환 가능합니다 ),
	이런 상황에선 lock 객체 데이터 멤버 역시 이동 가능해야 합니다.
- ```std::unique_lock``` 은 인스턴스가 파괴되기 전에 그들의 lock 을 양도 하는 것을 허용합니다.
	- 따라서 mutex 처럼 ```unlock()``` 멤버 함수를 이용해 할 수 있습니다.
	- ```std::unique_lock``` 은 mutex 와 같은 기본적인 locking 과 unlocking 멤버 함수 기능을 제공합니다.
	- 이를 제공합으로서 이것은 ```std::lock``` 과 같이 generic functions 과 같이 사용 가능합니다.
- ```std::unique_lock``` 객체가 파괴되기전 lock 을 해제가 가능 하다는 건,
	특정한 코드 branch 에서 lock 이 명백하게 필요 없어 졌을 때 lock 을 선택적으로 해제할 수 있음을 의미합니다.
	- 이것은 애플리케이션의 성능에 매우 중요한 요소가 됩니다.
		- 필요 이상으로 lock 을 잡고 있으면, lock 을 대기하는 다른 스레드가 필요이상으로 오래 진행을 방해 받기 때문입니다.


### 3.2.8 Locking at an appropriate granularity

- lock 의 *granularity* 는 이전 섹션 3.2.3 다뤘습니다 :
	-  lock 의 *granularity* 는 single lock 에 의해 보호되는 데이터의 양을 설명하기 위한 *hand-waving* 용어입니다.
- 세밀한 lock 은 작은 양의 데이터를 보호하고, 대단위 lock 은 많은 양의 데이터를 보호합니다.
- 대단위 lock 의 선택에서 데이터 보호됨을 보장 하는것 뿐 아니라,
lock 이 실질적으로 필요할 때만 동작함을 보장 하는 것 또한 매우 중요한 이슈입니다.


- 우리는 일상 생활에서 다음과 같은 매우 짜증 스러운 상황을 본 적이 있을 것 입니다.  
	- 당신은 슈퍼마켓에서 야채로 꽉찬 카트를 가지고 계산을 위해 줄서서 기다리고 있습니다.
	그런데 이 때 계산을 받고 있던 사람이 갑자기 크랜배리 소스를 빠뜨린 것을 깨닫고는 기다리는 모두를 뒤로한채 그것을 찾으러 가버렸습니다.
	또는 계산원은 계산할 준비를 이제 막 하고 있고 손님은 계산대 앞에서 지갑을 찾기 시작했습니다.
	만약 이 때 모든 사람이 사려고 한 물건을 이미 다 준비하고,
	적절한 지불 수단을 미리 준비한 상태에서 체크아웃을 한다면 모든 작업 진행이 더 쉬워질 것 입니다.
- 이와 같은 일은 스레드에도 적용됩니다.  
	- 만약 다중 스레드가 같은 자원을 기다리고 있다면 ( 계산하는 직원 ),
	그리고 어떤 스레드가 필요 이상으로 lock 을 획득 하고 있다면,
	이는 전체 대기 시간을 증가시킬 것 입니다. ( 당신이 계산대에 도착해서 크랜베리 소스를 찾기 전까진 기다리지 않습니다. )


- 한가지 가능한 해결 방법은, 공유 데이터를 실제로 접근할때만 mutex 를 lock 하는 것입니다;
	- 파일 I/O 와 같은 시간을 오래 지체하는 작업은 lock 을 획득한 상태에서 하지 말아야 합니다.
	파일 I/O 는 전형적으로 메모리에서 같은 양의 데이터를 읽거나 쓰는 것보다 수백배 ( 또는 수천 ) 느립니다.
	그렇기 때문에 만약 파일로의 접근을 막는게 정말로 의도한게 아니라면,
	lock 을 획득한 채 I/O 를 수행하는 것은 다른 스레드들을 불필요한 지연을 겪게 할 것 입니다 ( 왜냐하면 다른 스레드들은 그동안 lock 을 얻기위해 대기할 것 입니다. ),
	또한 다중 스레드의 이점 역시 사라질 것 입니다.


- ```std::unique_lock``` 는 이런 상황에 유용합니다. 왜냐하면 코드가 더이상 공유 데이터에 접근할 필요가 없을 때 ```unlock()``` 을 호출할 수 있고,
	다시 접근이 필요할 때 코드에서 다시 ```lock()``` 을 호출할 수 있기 때문입니다.


```c++
void get_and_process_data()
{
	std::unique_lock<std::mutex> my_lock(the_mutex);
	some_class data_to_process = get_next_data_chunk();
	my_lock.unlock(); /* (1) */

	result_type result = process(data_to_process);

	my_lock.lock(); /* (2) */
	write_result(data_to_process,result);
}
```
- ```process()``` 을 호출할 때 mutex 를 lock 할 필요가 없습니다.
따라서 ```process()``` 를 호출하기 전에 (1) lock 을 수동적으로 해제해야 하고 lock 은 ```process()``` 작업 이후 다시 (2) 에서 획득해야 합니다.  
	- 만약 전체 데이터 구조를 하나의 mutex 만을 가지고 보호한다면,
	더 많은 lock 경합이 일어날 것이고,
	lock 유지 시간이 길어질 것 입니다.  
	- more of the operation step 은 같은 mutex 에 대한 lock 을 필요로 할 것이고,
	lock 은 더 오랜 시간 유지될 것입니다.   
	- 따라서 이런 두배의 whammy 비용은 가능한한 세밀한 locking 으로 바꿈으로서 두배의 인센티브로 작용 할 수 있습니다.



- 예로 보였듯이, 적절한 *granularity locking* 이란 데이터 양에 대한 lock 뿐 아니라;
lock 의 유지 시간과, lock 유지 동안에 어떤 작업을 할 것인가를 포함합니다.
일반적으로, lock 은 가능한 필요한 작업을 하는데 걸리는 최소 시간만을 유지해야 합니다.
이것을 또한 lock 이후 또 다른 lock ( 심지어 이것이 데드락에 빠지지 않는 다는 사실을 알고 있어도 ) 을 하거나,
I/O 가 끝나는 것을 기다리는 것과 같은 시간을 많이 먹는 작업은 절대적으로 필요하지 않는한 해선 안된다는 뜻입니다.


- Listing 3.6 과 3.9 의 교환 연산은 두개의 mutex 의 locking 을 필요로 합니다.
이는 명백하게 각각의 객체에 대해 동시적으로 접근을 필요로 합니다. 이게 어떤 차이를 만들까요?
	- 일반적인 int 형의 데이터 멤버를 비교하는 작업을 시도한다고 가정해 봅시다.
	int 는 복사 비용이 매우 적습니다,
	그래서 값의 비교 및 복사를 위해 객체 lock 을 유지하는 동안,
	각각 객체의 비교를 위한 데이터를 복사할 수 있습니다.  
	- 이것은 각각의 mutex 를 최소한의 양만큼 lock 을 유지했다는 것을 뜻하고,
	또한 locking 중 다른 lock 을 하지 않았다는 것을 뜻합니다.


- 다음의 listing 에서 보여주는 것에 따르면 클래스 Y 는 이런 케이스를 보여주며, 평등 비교 연산을 하는 예를 보여줍니다.

####Listing 3.10 Locking one mutex at a time in a comparison operator
```c++
class Y
{
	private:
		int some_detail;
		mutable std::mutex m;
		int get_detail() const
		{
			std::lock_guard<std::mutex> lock_a(m); /* (1) */
			return some_detail;
		}
	public:
		Y(int sd):some_detail(sd){}
			friend bool operator == (Y const& lhs, Y const& rhs)
			{
				if(&lhs==&rhs)
					return true;
				int const lhs_value = lhs.get_detail(); /* (2) */
				int const rhs_value = rhs.get_detail(); /* (3) */
				return lhs_value == rhs_value; /* (4) */
			}
};

```

- 이 예제에서, 비교 연산자는 멤버 함수 get_detail() (2), (3) 에서 비교될 값을 첫번째로 검색합니다.
이 함수는 (1) lock 으로 보호되는 동안에 값을 검색합니다.
비교 연산자는 검색한 값들을 비교합니다. (4)


Note, however, that as well as reducing the locking periods so that only one lock is held at a time (and thus eliminating the possibility of deadlock),
this has subtly changed the semantics of the operation compared to holding both locks together.   
하지만 이런 semantics of the operation 의 미묘한 차이는 각자 lock 을 유지했을 때와 비교하여,
locking 유지 시간이 줄어드는 만큼 한 순간에 오직 하나의 lock 이 유지된 다는 점을 주의해야 합니다. ( 이것은 데드락의 가능성을 줄어듭니다 )???

- listing 3.10 에서, 만약 연산자가 참을 반환하면, 이 시점에 포인트 값 lhs.some_detail 은 또다른 포인트 값 rhs.some_detail 이 같다는 것을 의미합니다.
	- 이 값은 두 읽기과정 사이에서 어떤 식으로든 변경되었을 수 있습니다;
	- 예를 들어, 이 값은 (2)와 (3) 사이에 무의미한 비교 렌더링 사이에서 교환되었을 수 있습니다.  
	인스턴트의 값들이 실제로 같은 순간이 한번도 없었음에도 불구하고 동등 연산자는 참을 리턴할 것입니다.


It’s therefore important to be careful when making such changes that the semantics of the operation are not changed in a problematic fashion:   
그러므로 이런 semantics of the operation 의 변화가 일어나는 상황에서는 조심하는게 중요합니다.
이런 문제 유형에서는 연산자의 의미가 변하지 않는다.?????


- 만약에 전체 실행 과정중에 필요한 순간에 lock 을 가지고 있지 않는다면, 교착 상태에 빠질 것입니다.
때때로, 데이터 구조로의 접근이 모두 같은 수준의 레벨이 아닌 경우,  *granularity* 의 적절한 레벨이 없을 수 있습니다.
이런 상황에서는, 일반적인 std::mutex 대신에 다른 방식을 쓰는 것이 적절할 수 있습니다.

## 3.3 Alternative facilities for protecting shared data

- mutex 들이 가장 일반적으로 쓰이는 방법이지만, 공유 데이터를 보호할 수 있는 유일한 방법이 아닙니다.
이런 특정한 상황에서 좀더 적절한 보호를 제공해줄 대안들이 존재합니다.  
	- 극단적인 케이스 중 하나는 ( 하지만 일반적으로 일어나는  ) 공유 데이터가 초기화 과정에서 동시 접근에 대한 보호가 필요하지만, 이후 명시적인 동기화는 필요하지 않는 상황입니다.


This might be because the data is read-only once created, and so there are no possible synchronization issues, or it might be because the necessary protection is performed implicitly as part of the operations on the data.   
이것은 데이터가 읽기 전용으로 만들어 졌기 때문에,  그리고 동기화 이슈에 관한 가능성이 전혀 없고, 또는 보호가 필요한 부분은 데이터의 대한 작업의 일부로 암시적으로 행해지기 때문입니다. ???


In either case, locking a mutex after the data has been initialized, purely in order to protect the initialization, is unnecessary and a needless hit to performance.  
어느 경우에나, 초기화 보호를 위해서 데이터를 초기화 한 후에 mutex 를 locking 하는 것은 불필요 하며, 성능에 쓸모없는 영향을 줄 것 입니다.
이것이 C++ 표준이 초기화 중 공유 데이터를 보호하기 위한 메커니즘을 제공하는 이유 입니다.

### 3.3.1 Protecting shared data during initialization

정말 필요하지만 생성 비용이 매우 비싼 공유 자원이 있다고 가정해 봅니다.
아마 이 자원은 데이터 베이스 연결을 열거나, 많은 메모리를 할당할 것 입니다.
이러한 Lazy 초기화는 싱글 스레드 코드에서 일반적으로 쓰입니다.
이는 각 연산에서 필요로 하는 자원이 있을때 이 자원이 초기화 됬는지 검사를 하고, 이것이 사용되기 전에 초기화 합니다. :


```c++
std::shared_ptr<some_resource> resource_ptr;
void foo()
{
	if(!resource_ptr)
	{
		resource_ptr.reset(new some_resource); /* (1) */
	}
	resource_ptr->do_something();
}
```

만약 공유 자원이 동시 접근에서 안전하다면, 이 코드를 멀티스레드 코드로 변경할 때 보호가 필요한 부분은 오직 초기화 부분 (1) 입니다.
하지만 다음에 나오는 listing 과 같은 naive 한 변경은 불필요하게 자원을 소비하는 스레드 직렬화를 야기 시킬 수 있습니다.
이것이 스레드가 mutex 를 기다리는 이유입니다. 이는 리소스가 이미 초기화 됬는지 여부를 체크합니다.


####Listing 3.11 Thread-safe lazy initialization using a mutex
```c++
std::shared_ptr<some_resource> resource_ptr;
std::mutex resource_mutex;
void foo()
{
	std::unique_lock<std::mutex> lk(resource_mutex);
	if(!resource_ptr)
	{
		resource_ptr.reset(new some_resource);
	}
	lk.unlock();
	resource_ptr->do_something();
}
```

- 이코드는 불필요한 직렬화 문제를 보여주기 충분한 일반적인 코드 입니다.
이는 많은 사람들이 더 나은 방법을 찾기 위해 노력하고 있는,
locking 패턴을 두번씩 검사하게 하는 악명 높은 문제입니다
	- 포인터는 (1) 에서 우선 lock 획득 없이 읽고 ( 아래 코드에 있듯이 ),
	그리고 포인터가 NULL 일 경우만 lock 을 획득합니다.
	- 포인터는 (2) lock 을 획득하고 다시 검사 합니다.( 두번 검사 하는 부분입니다. )
	이 케이스에서 다른 스레드는 첫번째 포인터 검사와 이 스레드가 lock 을 획득하는 사이에 초기화를 마칩니다.


```c++
void undefined_behaviour_with_double_checked_locking()
{
	if(!resource_ptr) /* (1) */
	{
		std::lock_guard<std::mutex> lk(resource_mutex);
		if(!resource_ptr) /* (2) */
		{
			resource_ptr.reset(new some_resource); /* (3) */
		}
	}
	resource_ptr->do_something(); /* (4) */
}
```

Unfortunately, this pattern is infamous for a reason:
it has the potential for nasty race conditions, because the read outside the lock (1) isn’t synchronized with the write done by another thread inside the lock (3) .   
- 불행히도, 이런 패턴은 다음과 같은 이유로 악명이 높습니다:  
	-  이것은 잠재적인 nasty 교착 상태입니다, 왜냐하면 lock 의 범위 밖에서 읽는 (1) 은 다른 스레드가 lock 범위 안에서 하는 작업 (3) 쓰기 로 인해 동기화에 실패합니다.
	- 그 결과로 이것은 자신의 포인터 뿐만 아니라 객체의 포인터 까지 포함시키는 교착 상태를 만들고;
	심지어 스레드가 다른 스레드로 인해 쓰인 포인터를 확인 한다 해도,
	그것은 some_resource 의 새로 생긴 인스턴스가 아닐 것이고,
	그 결과로 (4) do_somting() 호출 작업은 부정확한 값으로 연산을 하게 될 것입니다.
- 이는 C++ 에서 데이터 레이스로 정의되는 교착 상태의 한 종류 중 하나입니다.
그리고 이는 *undefined behavior* 로 지정되었습니다. 그러므로 이런 문제는 반드시 피해야 합니다.



챕터 5에서는 메모리 모델에 대한 상세와, 무엇이 데이터 레이스를 구성하는 가에 대해 논의합니다.

C++ 표준 위원회 또한 이를 중요한 하나의 시나리오로 보기 때문에,
C++ 표준 라이브러리는 std::once_flag 와 std::call_once 를 제공하여 이런 상황을 조절할 수 있도록 제공합니다.


mutex 를 lokcing 하고 명시적으로 포인터를 검사하는 것 보다,
모든 스레드가 std::call_once 를 사용하는 것만으로도,
the pointer will have been initialized by some thread (in a properly synchronized fashion) by the time std::call_once returns.
가 안전하다는 것을 확신 할 수 있습니다.

Use of std::call_once will typically have a lower overhead than using a mutex explicitly,
especially when the initialization has already been done, so should be used in preference where it matches the required functionality.  
std::call_once 의 사용은 일반적으로 명시적인 mutex 의 사용 하였을 때 보다 오버헤드가 적습니다.  
특히 이미 초기화가 끝나, 필요한 기능과 일치할 때 오버헤드가 적습니다. ???


다음의 예는 listing 3.11 과 같은 작업을 하지만, std::call_cone 를 이용하여 다시 작성하였습니다.

In this case, the initialization is done by calling a function, but it could just as easily have been done with an instance of a class with a function call operator.   
이 케이스에서, 초기화는 함수의 호출로 인해 끝났지만, 함수 호출 연산자의 클래스 인스턴스로도 쉽게 수행 될 수 있습니다.

인수로 함수나 조건을 받는 표준 라이브러리의 대부분 함수들과 마찬가지로,
std::call_once 는 어떠한 함수나 호출 가능한 객체 와 함께 수행합니다.

```c++
std::shared_ptr<some_resource> resource_ptr;
std::once_flag resource_flag; /* (1) */
void init_resource()
{
	resource_ptr.reset(new some_resource);
}
void foo()
{
	std::call_once(resource_flag,init_resource);
	resource_ptr->do_something();
}
```

In this example, both the std::once_flag (1) and data being initialized are namespace-scope objects, but std::call_once() can just as easily be used for lazy initialization of class members, as in the following listing.  
이 예제에서, 초기화 되는 std::once_flag (1) 과 데이터는 네임스페이스 범위 영역 객체입니다, 하지만 std::call_once 는 다음의 listing 에서와 같이 lazy 초기화 클래스 멤버로서 쉽게 쓸 수 있습니다.


####Listing 3.12 Thread-safe lazy initialization of a class member using std::call_once
```c++
class X
{
	private:
		connection_info connection_details;
		connection_handle connection;
		std::once_flag connection_init_flag;
		void open_connection()
		{
			connection=connection_manager.open(connection_details);
		}
	public:
		X(connection_info const& connection_details_):
			connection_details(connection_details_)
	{}
		void send_data(data_packet const& data) /* (1) */
		{
			std::call_once(connection_init_flag,&X::open_connection,this); /* (2) */
			connection.send_data(data);
		}
		data_packet receive_data() /* (3) */
		{
			std::call_once(connection_init_flag,&X::open_connection,this); /* (4) */
			return connection.receive_data();
		}
};
```

- 이 예제에서, 초기화는 (1) send_data() 의 첫 호출 또는 (3) receive_data() 의 첫 호출 때 이루어 집니다.


The use of the member function open_connection() to initialize the data also requires that the this pointer be passed in.  
데이터 초기화를 위한 멤버 함수 open_connection() 는 의 사용은 패스드 인 된 포인터를 필요로 합니다 ??

Just as for other functions in the Standard Library that accept callable objects, such as the constructor for std::thread and std::bind() ,   
표준 라이브러리에서 std::thread 나 std::bind() 의 생성자와 같은 호출가능한 객체의 접근 하는 다른 함수와 같이 ??


이것은 (2) std::call_once() 에 추가적인 인자를 전달함으로서 이루어집니다.
이것은 말할필요도 없이 std::mutex 처럼 std::once_flage 인스턴스는 복사할수도 이동할수도 없습니다.
그렇기 때문에 이처럼 클래스 멤버로 사용하려 한다면, 명시적으로 이러한 특별한 멤버 함수가 필요하다는 것을 정의해야 합니다.


초기화 상황에서의 잠재적 교착 상태에 대한 시나리오는 정적으로 지역 변수를 선언하는 것 입니다.

이러한 변수의 초기화는 처음 변수의 선언때만 정의되도록 제어됩니다.
for multiple threads calling the function, this means there’s the potential for a race condition to define first.   
멀티 스레드에서 함수를 호출하기 위해서, ???


C++11 이전의 많은 컴파일러에서는, 이런 교착 상태가 실질적 문제가 됩니다.
멀티 스레드가 자신들이 처음으로 변수를 초기화 하고 있다고 믿고 있거나,
다른 스레드가 초기화가 미쳐 끝마치기 이전에 이 것을 사용하려고 하기 때문입니다.


In C++11 this problem is solved: the initialization is defined to happen on exactly one thread, and no other threads will proceed until that initialization is complete,   
C++11 에서 이런 문제가 해결 되었습니다 :
> 초기화는 정확히 한 스레드에서 일어나도록 정의하고, 다른 어떤 스레드도 초기화가 마치기 전까지 진행할 수 없습니다. 따라서 이런 어떤 스레드가 초기화를 진행 할지에 대한  교착문제는 어떤 문제도 되지 않습니다.


This can be used as an alternative to std::call_once for those cases where a single global instance is required:  
이것은 단일 전역 인스턴스를 필요로 하는 부분의 대안으로


```c++
class my_class;
my_class& get_my_class_instance()
{
	static my_class instance; (1)
	return instance;
}
```

멀티 스레드는 초기화 과정에서의 교착 상태에 대한 어떠한 걱정없이 (1) get_my_class_instance() 를 안전하게 호출할 수 있습니다.
초기화 과정에서만의 데이터 보호는 좀더 일반적인 시나리오에서의 특별한 경우입니다.
가끔씩 갱신되는 데이터 구조가 있습니다. 대부분의 경우, 이러한 데이터 구조는 읽기 전용이고, 멀티 스레드에 의해 동시적으로 쉽게 읽혀 집니다, 하지만 때때로 데이터 구조의 갱신이 필요할 때가 있습니다.


What’s needed here is a protection mechanism that acknowledges this fact.
이러한 사실을 인정하고 보호 메커니즘을 필요로 합니다. ??



### 3.3.2 Protecting rarely updated data structures

- 도메인 네임을 올바른 IP 주소로 풀어주는 DNS 엔트리의 캐시를 저장하는 테이블을 생각해 봅시다.
일반적으로 주어진 DNS 엔트리는 대부분의 경우 오랜시간 동안 변함 없이 몇년동안 남겨져 있을 것 입니다.
유저가 다른 웹 사이트에 방문함에 따라 새로운 엔트리는 시간이 갈수록 테이블에 쌓여가고, 그러므로 데이터는 큰 변함없이 남아있을 것 입니다.  
	- 이것이 바로 주기적인 캐시 엔트리의 유효성 검사의 중요성 입니다, 하지만 이것은 여전히 실질적 변화가 있을 때만 갱신을 필요로 합니다.
	- 정보의 갱신이 매우 적음에도 불구하고, 이런 일은 여전히 발생하며, 만약 이 캐시에 멀티스레드가 접근한다면, 어떤 스레드도 broken 데이터 구조를 읽지 않음을 보장하도록 데이터 갱신동안의 적절한 보호를 필요로 할 것입니다.
	- 읽기와 갱신의 동시성을 고려하여 이에 맞는 특별히 디자인 ( 6 장과 7 장에 나온 ) 되거나 이런 특정한 목적에 맞는 데이터 구조가 없이는,
이러한 종류의 업데이트는 스레드가 작업이 완료될 때 까지 데이터 구조에 상호 배제적으로 접근하는 방식이 필요로 합니다.
변경이 끝나면, 데이터 구조는 다시금 멀티 스레드의 동시적인 접근에서 안전해 집니다.


- std::mutex 를 데이터 구조 보호에 사용하는 것은 지나치게 비관적인 방법입니다, 데이터 구조가 수정 없이 읽기만 한다면 이는 데이터의 동시적 읽기의 가능성을 제거하게 됩니다. 따라서 우리는 다른 종류의 mutex 가 필요합니다.
	- 이러한 종류의 mutex 는 전형적으로 리더스-라이트 mutex 라고 부릅니다. 이는 두가지 종류의 사용법이 있는데 배타적으로 단 하나의 "wirter" 또는 공유 스레드만 접근 가능한 방법과, 동시적으로 읽기 가능한 "reader"  멀티 스레드 들 입니다.
	- The new C++ Standard Library doesn’t provide such a mutex out of the box, although one was proposed to the Standards Committee.
	- 새로운 C++ 표준 라이브러리는 표준 위원회에 제시되었음에도 불구하고, 이런 특별한 mutex 를 제공하지 않습니다.
	- 이 제안이 받아들여지지 않았기 때문에, 이번 섹션의 예제에서 Boost 라이브러리를 사용합니다. 이 Boost 라이브러리는 이런 제안에 기반됩니다.

- 챕터 8 에서 다루게 되듯이, 이런 mutex 의 사용은 만변 통치약이 아닙니다, 그리고 성능은 프로세서의 갯수와 읽기와 갱신을 가진 스레드의 업무량에 좌우 됩니다.
- 타겟 시스템에서 추가적인 복잡성이 실제로 이득이 있는지 확신하기 위해선, 코드의 성능을 프로파일링 하는 것은 매우 중요합니다.
- 동기화를 위하여 std::mutex 인스턴스를 사용하기 보단, boost::shard_mutex 인스턴스를 사용해보세요.
- 갱신 작업은, std::lock__guard <bosst::shared_mutex> 와 std::unique_lock<boost::shared_mutex> 는 std::mutex 를 대신하여 locking 할 수 있습니다.
	- 이는 std::mutex 와 같인 배타적인 접근을 보장합니다.
	- 이 스레드들은 boost::shared_lock<bost::shared_mutex> 를 사용하여 공유 접근을 얻음으로서 갱신이 필요 없습니다.
	- 이는 std::unique_lock 처럼 쓰이는데, 차이점은 boost::shared_mutex 에서는 멀티 스레드가 동시에 공유 lock 을 가질 수 있습니다.
	- 공유 lock 의 유일한 제약조건은, 스레드가 배타적인 lock 을 획득하려고 하면 다른 모든 스레드가 lock 을 해제 하기 전까지 블록 당할 것 입니다.
	그리고 스레드가 배타 lock 을 가지고
	있다면, 다른 어느 스레드도 이 배타 lock 이 해제되기 전까진 공유 lock 이나 배타 lock 을 가질 수 없습니다.

- 다음의 listing 은 위에서 묘사했던 간단한 DNS 캐시를 보여주며, std::map 을 이용하여 캐시 데이터를 보유하고, boost::shared_mutex 를 이용하여 보호합니다.


####Listing 3.13 Protecting a data structure with a boost::shared_mutex
```c++
#include <map>
#include <string>
#include <mutex>
#include <boost/thread/shared_mutex.hpp>

class dns_entry;
class dns_cache
{
	std::map<std::string,dns_entry> entries;
	mutable boost::shared_mutex entry_mutex;
public:
	dns_entry find_entry(std::string const& domain) const
	{
		boost::shared_lock<boost::shared_mutex> lk(entry_mutex); /* (1) */
		std::map<std::string,dns_entry>::const_iterator const it=
			entries.find(domain);
		return (it==entries.end())?dns_entry():it->second;
	}
	void update_or_add_entry(std::string const& domain,
			dns_entry const& dns_details)
	{
		std::lock_guard<boost::shared_mutex> lk(entry_mutex); /* (1) */
		entries[domain]=dns_details;
	}
};
```

- listing 3.13 에서 find_entry() 는 boost::shraed_lock<> 인스턴스를 이용하여, 공유, (1) read-only 접근을 보호 합니다.
그렇기 때문에 다른 멀티 스레드들도 문제 없이 find_entry() 를 동시적으로 호출 가능합니다.  
- 반면에, update_or_add_entry() 는 std::lock_guard<> 인스턴스를 사용하는데,
	이는 테이블이 (2) 갱신되는 동안 배타적인 접근을 제공합니다;
	- 이는 다른 스레드가 update_or_add_entry() 를 호출하여 데이터를 갱신하는 것을 방지할뿐만 아니라,
	find_entry() 를 호출하는 다른 스레드 모두를 블록합니다.


### 3.3.3 Recursive locking

- std::mutex 에서는, mutex 가 lock 을 이미 가진 상태에서 다시금 lock 을 시도하면 에러가 발생합니다, 그리고 *undefined behavior* 를 발생시킬 것 입니다. 하지만, 스레드가 같은 mutex 를 첫 번째 획득한 lock 의 해제 없이 재획득 해야만 하는 상황이 있습니다.
이런 경우를 위해, C++ 표준 라이브러리는 std::recursive_mutex 를 제공합니다.   
	- std::mutex 와 동일한 기능을 하지만,
	같은 스레드의 단일 인스턴스에 대해서 반복적으로  lock 을 획득 할 수 있습니다.  
	- 다른 스레드 mutex 의 lock 을 획득하기 위해선 당신이 획득한 모든 lock 을 해제해야 합니다.  
		- lock() 을 세번 호출했다면, unlock() 역시 3번 호출해야 합니다.

- 올바른 std::lock_gurad<std::recursivd_mutex> 와 std::unique_lock<std::recursive_mutex> 의 사용은 이러한 문제를 해결합니다.
만약 recursive mutex 를 사용하기 원한다면, 설계를 바꿔야 할 것입니다.


- 일반적으로  recursive mutex 는 클래스에서 멤버 데이터에 대한 멀티 스레드의 동시적 접근으로부터 보호하기 위해 사용합니다.


Each public member function locks the mutex, does the work, and then unlocks the mutex. However, sometimes it’s desirable for one public member function to call another as part of its operation. In this case, the second member function will also try to lock the mutex, thus leading to undefined behavior.
각각의 퍼블릭 멤버 함수는 mutex 를 lock 그리고 unlock 합니다.
하지만 때때로, 하나의 퍼블릭 멤버 함수가 오퍼레이션의 한 일부분으로 다른 함수를 호출해야 할 때가 있습니다.
이런 상황에서, 두번째 멤버 함수는 mutex 에 lock 을 시도하게 되고, 이로인해 *undefine behavior* 가 발생합니다.


*quick-and-dirty* 한 해결 방법은 mutex 를 recursive mutex 로 바꾸는 것 입니다.
이것은 mutex lock 이 두번째 멤버 함수에 성공하고, 이 함수가 진행을 계속 하는 것을 허용합니다.
하지만, 이 방법은 추천할 만한 방법은 아닌데, 안좋은 설계와 *sloppy* 한 생각으로 이끌 수 있기 때문입니다.


In particular, the class invariants are typically broken while the lock is held, which means that the second member function needs to work even when called with the invariants broken.
클래스의 *invariants* 는 보통 lock 이 유지되는 동안에 broken 되는데, 이것은 두번째 멤버 함수는 invariants 가 broken 된 상황에서 work 하기를 원한 다는 것을 뜻합니다. ????


It’s usually better to extract a new private member function that’s called from both member functions, which does not lock the mutex (it expects it to already be locked).
이것은 대체로 새로운 private 멤버 함수를 extrat 하는 것이 mutex 가 lock 되지 않은 ( 이미 lock 되어 있을 거라고 예상하는 ) 함수를 호출하는 것보다 낫습니다.  ??


You can then think carefully about the circumstances under which that new function can be called and the state of the data under those circumstances.
이러한 상황에서의 새로운 함수나 데이터의 호출은 다시금 생각해 봐야 합니다. ????



## Summary

- 이번 챕터는 스레드 간 데이터 공유할 때 발생할 수 있는 교착 상태 문제와, std::mutex 사용법 그리고 이런 문제를 피할 인터페이스 구축을 하는 방법에 대하여 논의하였습니다.
이를 통해 mutex 들이 만병 통치약이 아닌 것을 있었고, 이 mutex 로 인해 생기는 데드락 문제를 보았습니다.
그리고 C++ 표준 라이브러리가 제공하는 std::lock() 란 형태의 도구를 제공하여 이를 피하는 방법 역시 볼 수 있었습니다.

- 데드락을 피하는 몇가지 테크닉인 소유권 이전과 적절한 locking 범위를 선택하는 이슈를 간단히 살펴보았습니다.
마지막으로, 대안 방법인 특정 상황에서 제공하는 데이터 보호 기능인 std::call_once() 와 boost::shared_mutex 와 같은 기능을 다뤘습니다.  
하지만 한가지 아직 다루지 않은 이슈가 있는데, 이것은 다른 스레드 부터의 입력을 기다리는 경우 입니다.

- 스레드 안정적인 스택을 가정해봅시다. 만약 스택이 비어있다면 예외상황을 일으킬 것이고,
한 스레드는 다른 스레드가( 스레드 안정적인 스택의 다른 주요 사용자 ) 스택에 데이터를 넣기를 기다리고 있습니다,
이 경우 스레드는 데이터를 반복적으로 pop 하는 것을 시도하고, 만약 에러가 발생하면 재시도를 합니다.  
이런 소비적인 작업은 어떠한 실제적인 작업은 진행하지 않고, 검사를 수행하는데에만 시간을 허비합니다.
실제로, 실행중인 시스템에서 일정하고 주기적인 검사는 다른 스레드의 작업을 방해할 수 있습니다.
이 때 필요한 것은 다른 스레드가 작업을 완료시킬때 CPU 의 자원 소비없이 기다리는 방법 입니다.


- 챕터 4는 공유 데이터를 보호하기 위한 기능의 생성에 대해 논의하고, C++ 에서 스레드 간의 동기화 작업에 대한 다양한 메커니즘을 소개합니다.
그리고 챕터 6 에서는 이러한 재사용 가능한 데이터 구조를 어떻게 만드는지 보여줍니다.
