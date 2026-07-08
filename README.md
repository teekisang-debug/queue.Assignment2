//Queue
#include<stdio.h>
#define MAX 5

int queue [MAX];
int front=-1, rear=-1;

int enqueue(int x) { // Fixed: added 'int' data type
	if(rear == MAX-1) {
		printf("The Q is full!!\n");
	}
	else{
		if(front==-1) front=0;
		rear++;
	    queue[rear] = x;
	    printf("%d has been Queued! \n", x);
	}
    return 0;
}

int dequeue(){
	if(front==-1 || rear==-1){ // Fixed: logical or, and resetting handled correctly
		printf("The Q is Empty!! \n");
		return -1;
	}
	else
	{
		int x = queue[front]; // Fixed: Get the item FIRST
		if(front == rear){
		    front=rear=-1; // Reset if it was the last item
		} else {
            front++; // Otherwise, move front forward
        }
		printf("%d has been dequeued! \n",x);
		return x;
	}
}

int main(int argc, char** argv)
{
	enqueue(10);
	enqueue(20);
	enqueue(30);
	enqueue(40);
	enqueue(50);
	enqueue(60);//full
	dequeue();
	dequeue();
	dequeue();
	dequeue();
	dequeue();
	dequeue();//empty
    return 0;
}
