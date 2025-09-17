
# Sorting and Searching Algorithms in C

---

## Program 1: Bubble Sort
```c
#include <stdio.h>
void main()
{
    int array[100], n, i, j, swap;
    printf("Enter number of elements:");
    scanf("%d", &n);
    printf("
Enter %d Numbers:
", n);
    for(i = 0; i < n; i++)
    {
        scanf("%d", &array[i]);
    }
    for(i = 0; i < n - 1; i++)
    {
        for(j = 0; j < n - i - 1; j++)
        {
            if(array[j] > array[j+1])
            {
                swap = array[j];
                array[j] = array[j+1];
                array[j+1] = swap;
            }
        }
    }
    printf("Sorted Array:
");
    for(i = 0; i < n; i++)
    {
        printf("%d
", array[i]);
    }
}
```

---

## Program 2: Insertion Sort
```c
#include <stdio.h>
void insertionSort(int arr[], int n)
{
    int i, key, j;
    for (i = 1; i < n; i++) {
        key = arr[i];
        j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j = j - 1;
        }
        arr[j + 1] = key;
    }
}
void printArray(int arr[], int n)
{
    int i;
    for (i = 0; i < n; i++)
        printf("%d ", arr[i]);
    printf("
");
}
void main()
{
    int arr[100], n, i;
    printf("Enter number of elements:");
    scanf("%d", &n);
    printf("
Enter %d Numbers:
", n);
    for(i = 0; i < n; i++)
    {
        scanf("%d", &arr[i]);
    }
    insertionSort(arr, n);
    printf("Sorted Array:
");
    printArray(arr, n);
}
```

---

## Program 3: Selection Sort
```c
#include <stdio.h>
void main()
{
    int x, arr[100], i, n, pos, count, val, j, minx, minj;
    printf("Enter the number of elements to be sorted: ");
    scanf("%d",&n);
    printf("
Enter %d Numbers:
", n);
    for (i = 0; i < n; i++)
    {
        scanf("%d",&arr[i]);
    }
    for(i = 0; i < n; i++)
    {
        minj = i;
        minx = arr[i];
        for(j = i+1; j < n; j++)
        {
            if(arr[j] < minx)
            {
                minj = j;
                minx = arr[j];
            }
        }
        arr[minj] = arr[i];
        arr[i] = minx;
    }
    printf("Sorted Array:
");
    for(i = 0; i < n; i++)
    {
        printf("%d ",arr[i]);
    }
}
```

---

## Program 4: Heap Sort
```c
#include <stdio.h>
void main()
{
    int arr[100], n, i, j, c, heap_root, temp;
    printf("Enter the number of elements to be sorted: ");
    scanf("%d",&n);
    printf("Enter %d Numbers:
", n);
    for (i=0; i<n; i++)
    {
        scanf("%d",&arr[i]);
    }
    for (i=1; i<n; i++)
    {
        c = i;
        do
        {
            heap_root = (c-1)/2;
            if(arr[heap_root] < arr[c])
            {
                temp = arr[heap_root];
                arr[heap_root] = arr[c];
                arr[c] = temp;
            }
            c = heap_root;
        } while (c != 0);
    }
    printf("Heap array : ");
    for (i=0; i<n; i++)
        printf("%d ", arr[i]);
    for (j=n-1; j>=0; j--)
    {
        temp = arr[0];
        arr[0] = arr[j];
        arr[j] = temp;
        heap_root = 0;
        do
        {
            c = 2 * heap_root + 1;
            if ((arr[c] < arr[c + 1]) && c < j-1)
                c++;
            if (arr[heap_root] < arr[c] && c < j)
            {
                temp = arr[heap_root];
                arr[heap_root] = arr[c];
                arr[c] = temp;
            }
            heap_root = c;
        } while(c < j);
    }
    printf("\nSorted array : ");
    for (i=0; i<n; i++)
        printf("%d ", arr[i]);
}
```

---

## Program 5: Linear Search
```c
#include <stdio.h>
void main()
{
    int a[20], i, x, n;
    printf("How many elements?");
    scanf("%d",&n);
    printf("Enter array elements:\n");
    for(i=0; i<n; i++)
        scanf("%d",&a[i]);
    printf("\nEnter element to search:");
    scanf("%d",&x);
    for(i=0; i<n; i++)
        if(a[i]==x)
            break;
    if(i<n)
        printf("Element found at index %d",i);
    else
        printf("Element not found");
}
```

---

## Program 6: Binary Search
```c
#include <stdio.h>

int binsearch(int a[], int x, int low, int high)
{
    int mid;
    if (low > high)
    {
        return -1;
    }
    mid = (low + high) / 2;
    if (x == a[mid])
    {
        return (mid);
    }
    else if (x < a[mid])
    {
        return binsearch(a, x, low, mid - 1);
    }
    else
    {
        return binsearch(a, x, mid + 1, high);
    }
}

int main()
{
    int num, list[100], low, high, key, position;
    scanf("%d", &num);
    printf("\nEnter the elements of list:\n");
    for (int i = 0; i < num; i++)
    {
        scanf("%d", &list[i]);
    }
    for (int i = 1; i < num; i++)
    {
        if (list[i] < list[i - 1])
        {
            printf("Given input is not sorted\n");
            return 0;
        }
    }
    low = 0;
    high = num - 1;
    printf("\nEnter element to be searched: ");
    scanf("%d", &key);
    position = binsearch(list, key, low, high);
    if (position != -1)
    {
        printf("\nNumber present at %d", (position + 1));
    }
    else
    {
        printf("\nThe number is not present in the list");
    }
    return 0;
}
```
