#include <iostream>
#include <algorithm> // for sort
using namespace std;

double calculateMean(int arr[], int size) {
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += arr[i];
    }
    return static_cast<double>(sum) / size;
}

double calculateMedian(int arr[], int size) {
    sort(arr, arr + size); // Sort the array first
    if (size % 2 == 0) {
        
        return (arr[size/2 - 1] + arr[size/2]) / 2.0;
    } else {
        // Odd number of elements → middle element
        return arr[size/2];
    }
}

int calculateMode(int arr[], int size) {
    sort(arr, arr + size);
    int mode = arr[0];
    int maxCount = 1, count = 1;

    for (int i = 1; i < size; i++) {
        if (arr[i] == arr[i - 1]) {
            count++;
        } else {
            count = 1;
        }

        if (count > maxCount) {
            maxCount = count;
            mode = arr[i];
        }
    }
    return mode;
}

int main() {
    const int SIZE = 10;
    int arr[SIZE];

    cout << "Enter 10 integers:\n";
    for (int i = 0; i < SIZE; i++) {
        cout << "Element " << i+1 << ": ";
        cin >> arr[i];
    }

    cout << "\nArray elements: ";
    for (int i = 0; i < SIZE; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;

    cout << "Mean   = " << calculateMean(arr, SIZE) << endl;
    cout << "Median = " << calculateMedian(arr, SIZE) << endl;
    cout << "Mode   = " << calculateMode(arr, SIZE) << endl;

    return 0;
}
