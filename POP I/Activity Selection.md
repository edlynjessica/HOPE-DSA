## Activity Selection

### Problem Statement

A college is organizing sessions for different departments. Each session has a department name, a start time, and an end time.

Only one session can be conducted at a time.

Given the details of N sessions, determine the **maximum number of sessions that can be booked**.

### Input Format

- The first line contains an integer `N`, representing the number of available sessions.
- The next N lines contain:
  - Department name
  - Start time
  - End time

### Output Format

Print a single integer representing the maximum number of sessions that can be booked.

### Sample Input

```text
5
CSE 9 12
ECE 10 11
IT 11 13
ADS 12 14
MECH 13 15
```

### Sample Output

```text
3
```

### Explanation

A maximum of 3 sessions can be booked:

- ECE: 10–11
- IT: 11–13
- MECH: 13–15

All selected sessions can be conducted without scheduling conflicts.

### Approach: Greedy

1. Store each department's start and end times using a HashMap.
2. Copy the session timings into a 2D array.
3. Sort the array in ascending order of ending times.
4. Select the first session, as it has the earliest ending time.
5. Traverse the remaining sessions:
   - If the current session's start time is greater than or equal to the previously selected session's end time, select it.
   - Update the previous session.
   - Otherwise, skip the current session.
6. Print the total number of selected sessions.

### Java Code

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        int n=sc.nextInt();

        Map<String,int[]> activities=new HashMap<>();

        for(int i=0;i<n;i++) {
            String dept=sc.next();
            int start=sc.nextInt();
            int end=sc.nextInt();

            activities.put(dept,new int[]{start,end});
        }

        int[][] act=new int[n][2];
        int ind=0;

        for(int[] interval:activities.values()) {
            act[ind]=interval;
            ind++;
        }

        // sort in asc end time
        Arrays.sort(act,(a,b)->a[1]-b[1]);

        int count=0;
        int[] prev=act[0];

        for(int i=1;i<n;i++) {
            int[] curr=act[i];

            if(curr[0]>=prev[1]) {
                count++;
                prev=curr;
            }
        }

        System.out.println(count+1);
    }
}
```

### Complexity Analysis

- **Time Complexity:** `O(N log N)`
  - HashMap insertion: `O(N)` expected.
  - Copying values into the array: `O(N)`.
  - Sorting: `O(N log N)`.
  - Traversal: `O(N)`.

- **Space Complexity:** `O(N)`
  - HashMap and 2D array store N sessions.

### Key Concept

**Greedy Algorithm** – Choosing the session that finishes earliest leaves maximum room for scheduling subsequent sessions.
