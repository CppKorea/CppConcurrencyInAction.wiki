Chapter 07, Designing lock-free concurrent data structures
# Definitions and consequences
## Types of nonblocking data
## Lock-free data structures
## Wait-free data structures
## The pros and cons of lock-free data structures
# Examples of lock-free data structures
## Writing a thread-safe stack without locks
## Stopping those perky leaks:managing memory in lock-free data structures
## Detecting nodes that can't be reclaimed using hazard pointers
## Detecting nodes in use with reference counting
## Applying the memory model to the lock-free stack  
 memory ordering 을 변경하기전에 연산을 검토하고 필요한 관계에 대해 확인할 필요가 있다. 돌아가서 이 필요한 관계를 제공할수 있는 최소한의 memory ordering 을 찾아야 한다. 이것을 하기 위해서는 여러 다른 시나리오에서 쓰레드들의 관점에서 상황을 살펴보아야 한다. 최대한 간단한 시나리오는 한 쓰레드가 stack 에 data item 을 push() 을 수행하고 약간의 시간후에 다른 쓰레드에서 data item 을 pop() 을 수행하는 상황이다. 여기서 부터 시작해보자.  
 이 간단한 케이스에서 data 의 3개의 중요한 부분이 관여되어 있다. 첫째는 data:head 를 복사하는데 사용된 counted_node_ptr 이다. 둘째로는 head 가 참조한 노드 구조체이고, 세번재로는 그 노드가 가리키는 data item 이다.  
 push() 을 수행하는 쓰레드는 먼저 data item 과 노드를 구축하고(constructs, 생성) 그것을 head 로 만든다. pop() 을 수행하는 쓰레드는 먼저 head 값을 얻고 참조 카운트를 증가 시키기 위하여 head에 compare/exchange 반복문을 수행한다. 그 이후 next 값이 포함된 노드의 구조체를 읽는다. 지금 필요한 관계를 확인할수 있다. next 값은 일반적인 nonatomic 객체이다. 그래서 이것을 안전하게 읽기 위해서는 (push 하는 쓰레드에서)저장과 (pop 하는 쓰레드에서)읽는 과정사이는 happens-before relationship 이어야 한다. push() 에서 atomic 연산은 오직 compare_exchange_weak() 뿐이기 때문에 쓰레드 간에 happens-before relationship 을 얻을 수 있는 release 연산이 필요하다. compare_exchange_weak() 은 std::memory_order_release 나 stronger 이어야만 한다. compare_exchange_weak() 호출이 실패하면 아무것도 변하지 않고 반복문은 유지된다. 그래서 이 케이스에서는 단지 std::memory_order_relaxed 가 필요하다.  

```c++
void push( T const& data )
{
    counted_node_ptr new_node;
    new_node.ptr = new node( data );
    new_node.external_count = 1;
    new_node.ptr->next=head.load( std::memory_order_relaxed );

    while( !head.compare_exchange_weak( new_node.ptr->next,
                                        new_node,
                                        std::memory_order_release,
                                        std::memory_order_relaxed ) );
}
```

 pop() 코드는 어떨까? 필요한 happens-before relationship 을 얻기 위하여 next에 접근하기 전에 std::memory_order_acquire 나 stronger 연산이 있어야 한다. next 필드에 접근하기 위한 역참조하는 포인터는 increase_head_count() 에서 compare_exchange_strong() 으로 읽은 옜날 값이다. 그래서 성공한다면 그것에 대한 ordering 이 필요하다. push()에서의  호출처럼 exchange 이 실패하면 반복문을 다시 수행해야 한다. 그래서 실패시 relaxed ordering 을 사용하여야 한다.  

```c++
void increase_head_count( counted_node_ptr& old_counter )
{
    counted_node_ptr new_counter;

    do
    {
        ++new_counter.external_count;

    } while( !head.compare_exchange_strong( old_counter,
                                            new_counter,
                                            std::memory_order_acquire,
                                            std::memory_order_relaxed ) );

    old_counter.external_count = new_counter.external_count;
}
```

compare_exchange_strong() 호출이 성공하면

If the compare_exchange_strong() call succeeds,
you know that
the value read
had the ptr field set to what’s
now stored in old_counter.

읽은 값은 old_counter 에 저장된다.
읽은 값이 ptr 필드를 가지고 있는것을 알수 있다.
old_counter 에 지금 저장된 무언가

push()에서  저장하는 작업은 release 연산이었고 이 compare_exchange_strong() 은 acquire 연산이다. 저장하는 작업과 읽는 작업은 동기화되고 happens-before relationship 이다. 결론적으로 push()에서 ptr 필드를 저장하는 연산은 pop()에서 ptr->next 접근 전에 일어 난다. 그렇기 때문에 안전하다.  
 초기 head.load()의 memory ordering 은 이 분석에서는 상관없다. 그래서 그것을 위해서 std::memory_order_relaxed 를 안전하게 사용할수 있다.  
 다음은 old_head.ptr->next 을 head 로 설정하는 compare_exchange_strong() 이다. 이 쓰레드의 데이터 통합을 보장하기 위하여 이 연산은 아무것도 필요 없는가? 변경에 성공하면 ptr->data 에 접근하고 읽기 전에 push() 쓰레드에서 ptr->data 에 저장이 이루어 지는것을 확신할 필요가 있다. 그러나 이미 이것은 보장된다. increase_head_count() 의 acquire 연산은 push() 쓰레드의 저장 연산과 compare/exchange 사이에서 synchronizes-with relationship 을 보장한다. push()에서 데이터의 저장은 head 를 저장하기 전에 이루어진다. increase_head_count()의 호출은 ptr->data 을 읽기 전에 이루어진다. 이것은 happens-before relationship 이다. 그래서 pop() 에서 compare/exchange가 std::memory_order_relaxed 를 사용하더라도 모든것은 괜찮다. ptr->data가 변경되는 다른곳은 swap()을 호출하는 곳이다. 그래서 다른 쓰레드는 같은 노드에 연산을 수행할수 없다.; compare/exchange의 모든 요점이다.  
 compare_exchange_strong() 이 실패하면 old_head 의 새 값은 다음번 반복까지 관여하지 않는다. 그리고 increase_head_count() 에서 std::memory_order_acquire 가 이미 충분하다고 판단하였고 또한 std::memory_order-relaxed 도 역시 거기에서 충분하다고 판단하였다.  
 다른 쓰레드들은 어떤가? 다른 쓰레드가 안전하기 위해서는 어떠한 stronger 도 필요가 없는가? 대답은 ‘필요없다’이다. compare/exchange 연산으로 head 는 변경되기 때문이다. 왜냐하면 read-modify-write 연산이 있다. push()에서 compare/exchange의 앞부분의 release 순서의 부분으로 형성되어 있다. 그러므로 push() 에서  compare_exchange_weak()은 increase_head_count() 의 compare_exchange_strong()와 동기화된다. 동시에 많은 다른 쓰레드들이 head 를 변경할지라도 저장된 값을 읽는다.  
 마지막에 거의 다 왔다. 남아 있는 다룰 연산은 fetch_add() 이다.

 이 노드로부터 데이터를 반환받는 쓰레드는 진행되고
The thread
that got to return the data from this node
can proceed,
safe in the knowledge that no other thread can have modified the node data.

그러나 데이터 검색을 성공적으로 하지 못한 어떤 쓰레드는 노드의 데이터를 다른 쓰레드가 변경 한것을 알고 있습니다.; 참조된 data item 을 검색하는데 swap 이 사용된다. 그러므로 data race 를 피하기 위해서 delete 전에 swap() 이 이루어져야 할 필요가 있습니다. 이것을 하는 쉬운 방법은 성공적인 반환을 하는 가지에서 fetch_add() 는 std::memory_order_release 를 사용하고 다시 반복문을 수행해야 하는 fetch_add()는 std::memory_order_acquire 를 사용하도록 만든다. 그러나 이것은 과하다. 한 쓰레드는 단지 delete 를 수행한다.( count 를 0 으로 만드는것),

fetch_add()는 read-modify-write 연산이기 때문이다. 이것은 release 순서의 부분을 형성하고 있다. 그래서 추가적인 load() 와 같이 수행할수 있다. 다시 반복해야 하는 가지에서 참조 카운트를 0 으로 줄인다면 synchronizes-with relationship 을 얻기 위하여 std::memory_order_acquire 를 사용하여 참조 카운트를 다시 읽어야 한다. 그리고 fetch_add()는 std::memory_order_relaxed 를 사용해야 한다. 새로운 버젼의 pop()을 포함한 마지막 스택 구현물이 여기에 있다.  

Listing 7.12 A lock-free stack with reference counting and relaxed atomic operations
```c++
template<typename T>
class lock_free_stack
{
private:
    struct node;

    struct counted_node_ptr
    {
        int    external_count;
        node*  ptr;
    };

    struct node
    {
        std::shared_ptr<T>  data;
        std::atomic<int>    internal_count;
        counted_node_ptr    next;

        node( T const& data_ ):
        data( std::make_shared<T>( data_ ) ), internal_count(0)
        {
        }
    };

    std::atomic<counted_node_ptr>   head;

    void increase_head_count( counted_node_ptr& old_counter )
    {
        counted_node_ptr new_counter;

        do {

            new_counter=old_counter;
            ++new_counter.external_count;

        } while( !head.compare_exchange_strong( old_counter,
                                                new_counter,
                                                std::memory_order_acquire,
                                                std::memory_order_relaxed ) );

        old_counter.external_count = new_counter.external_count;
    }

public:
    ~lock_free_stack()
    {
        while(pop());
    }

    void push(T const& data)
    {
        counted_node_ptr   new_node;

        new_node.ptr = new node( data );
        new_node.external_count = 1;
        new_node.ptr->next = head.load( std::memory_order_relaxed );

        while( !head.compare_exchange_weak( new_node.ptr->next,
                                            new_node,
                                            std::memory_order_release,
                                            std::memory_order_relaxed ));
    }   

    std::shared_ptr<T> pop()
    {
        counted_node_ptr old_head = head.load( std::memory_order_relaxed );

        for(;;)
        {
            increase_head_count( old_head );
            node* const ptr = old_head.ptr;

            if( !ptr )
            {
                return std::shared_ptr<T>();
            }

            if( head.compare_exchange_strong( old_head,
                                              ptr->next,
                                              std::memory_order_relaxed ) )

            {
                std::shared_ptr<T>  res;

                res.swap( ptr->data );

                int const count_increase = old_head.external_count - 2;

                if( ptr->internal_count.fetch_add( count_increase,
                                                   std::memory_order_release )
                    ==-count_increase)
                {
                    delete ptr;
                }

                return res;
            }
            else if( ptr->internal_count.fetch_add( -1,
                                                    std::memory_order_relaxed )
                     == 1 )
            {
                ptr->internal_count.load( std::memory_order_acquire );

                delete ptr;
            }
        }
    }
};
```

꽤 힘든 작업이었다. 그러나 끝부분까지 왔고 스택을 보다 나아지게 만들었다. in a carefully thought-through mannger 에서 relaxed 연산을 사용함으로써
정확성에 영향을 주지 않고 성능을 향상 시켰다.  

As you can see, the implementation of pop() is now 37 lines rather than the 8 lines of the equivalent pop() in the lock-based stack of listing 6.1
and the 7 lines of the basic lock-free stack without memory management in listing 7.2.

lock free 큐를 작성하는 것으로 이동하여, 비슷한 패턴을 볼수 있다. lock free 코드에서 복잡한 많은 것들은 메모리 관리하는 것부터 온다.  

## Writing a thread-safe queue without locks
 큐에서의 push()와 pop() 연산은 자료구조의 다른부분을 접근하기 때문에 큐는 스택과는 약간 다른 방법으로 구현한다. 따라서 동기화해야하는 부분이 다르다. You need to ensure that changes made to one end are correctly visible to accesses at the other. 그러나 listing 6.6 에서 큐의 try_pop()의 구조는 listing 7.2 에서 lock free 스택의 pop() 과 크게 다르지 않다. 그렇기 때문에 lock free 코드는 다르지 않다는것을 충분히 알수 있다. 어떻게 하는지 한번 보자. 
 listing 6.6 에서 기반으로 한다면 2 노드 포인터가 필요 하다. 하나는 list 의 앞 부분이고 다른 하나는 끝 부분이다. 여러 쓰레드에서 이것들을 접근할것이고 mutex 를 사용하지 않기 위해서는 이것들은 atomic 이어야 합니다. 작은 변경 부터 시작해보자, see where it gets you. 아래에 있는 listing 에서 결과를 확인한다.

Listing 7.13 A single-producer, single-consumer lock-free queue
```c++
template<typename T>class lock_free_queue
{
private:
    struct node
    {
        std::shared_ptr<T> data;
        node*              next;

        node() : next(nullptr)
        {

        }
    };

    std::atomic<node*> head;
    std::atomic<node*> tail;

    node* pop_head()
    {
        node* const old_head=head.load();

        if( old_head == tail.load() )      //  <- <1>
        {
            return nullptr;
        }

        head.store( old_head->next );

        return old_head;
    }

public:
    lock_free_queue(): head(new node),
                       tail(head.load())
    {}

    lock_free_queue( const lock_free_queue& other ) = delete;
    lock_free_queue& operator=( const lock_free_queue& other ) = delete;

    ~lock_free_queue()
    {
        while( node* const old_head = head.load() )
        {
            head.store( old_head->next );
            delete old_head;
        }
    }

    std::shared_ptr<T> pop()
    {
        node* old_head = pop_head();

        if( !old_head )
        {
            return std::shared_ptr<T>();
        }

        std::shared_ptr<T> const res( old_head->data ); // <- <2>

        delete old_head;

        return res;
    }

    void push( T new_value )
    {
        std::shared_ptr<T> new_data( std::make_shared<T>( new_value ) );
        node*              p = new node;                 // <- <3>                 
        node* const        old_tail = tail.load()        // <- <4>

        old_tail->data.swap( new_data );                 // <- <5>
        old_tail->next = p;                              // <- <6>
        tail.store( p );                                 // <- <7>
    }
};
```

 언뜻보면 이것은 나쁘지 않다. 그리고 한번에 한 쓰레드가 push()을 호출하거나 오로지 한 쓰레드가 pop() 을 호출한다면 완벽하다. 이 케이스에서 중요한것은 전체 데이터를 보호하기 위한 push() 와 pop() 사이의 happens-before relationship 이다. tail에 저장연산<7>은 tail로 부터 읽는연산<1> 과 동기화 되어야 한다. 선행 노드의 데이터 포인터를 저장하는 연산<5>은 tail 에 저장하는 연산 전에 있어야 한다; 그리고 tail 로 부터 읽는 연산은 데이터 포인터로부터 읽는 연산<2>전에 위치해야 한다.  그래서 데이터를 읽기 전에 데이터를 저장이 이루어지고 모든것이 괜찮다. 그러므로 이것은 완벽하게 서비스 할수 있는 하나의 생산자, 하나의 소비자(SPSC) 큐이다.
 여러 쓰레드가 동시에 push()를 호출하거나 pop() 을 호출하면 문제가 발생한다. 먼저 push()을 보자. 만약 push()를 동시에 호출하는 2개의 쓰레드가 있다고 가정해 보자, 둘다 새로운 dummy 노드로 새로운 노드를 할당 받고, tail 로 부터 같은 값을 읽는다<4>. 그리고 결론적으로 데이터와 next 포인터를 설정할때<5><6> 같은 노드의 데이터 멤버를 둘다 갱신한다. 이것이 data race(데이터 경합?) 이다.
 pop_head()에도 비슷한 문제가 있다. 동시에 2개의 쓰레드가 호출하면 head 의 같은 값을 둘다 읽고 둘다 같은 next 포인터에 옜날 값을 덮어쓴다. 두 쓰레드다 망할 지름길인 같은 노드 를 찾았다고 생각한다. 하나의 쓰레드에서 아이템을 얻기 위하여 pop() 연산을 확실히 하는것 뿐만 아니라 다른 쓰레드도 head 을 읽어 노드의 next 멤버에 안전하게 접근하도록 하여야 한다. 이것은 정확하게 lock free 스택의 pop() 에서 보았던 문제이다. 그래서 그 해결책중 하나를 여기에 사용할 수 있다.
 pop() 연산도 해결된 문제라면 push() 연산은 어떻게 하는가? push() 연산과 pop() 연산 사이에 필요한 happens-before relationship 얻기 위한 문제가 여기에 있다. tail 를 갱신하기전에 dummy 노드에 데이터 아이템을 설정할 필요가 있다. 그러나 push()을 동시에 호출하는것은 같은 tail 포인터를 읽기 때문에 같은 데이터를 경쟁하는것을 의미한다.  

# Guidelines for writing lock-free data structures
## Guidelines: use std::memory_order_seq_cst for prototyping
## Guidelines: use a lock-free memory reclamation scheme
## Guidelines: watch out for the ABA Problem
## Guidelines: identify busy-wait loops and help the other thread-safe
# Summary
