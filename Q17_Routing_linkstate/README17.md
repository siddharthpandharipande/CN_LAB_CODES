# Practical: Implementation of Link State Routing Using Dijkstra's Algorithm

## 1. Program Code

```c
#include <stdio.h>
#include <string.h>

#define MAX 20
#define INF 100000000

char name[MAX][20];
int cost[MAX][MAX];
int N;

/* Find router index from its name */
int findRouter(char s[])
{
    int i;

    for (i = 0; i < N; i++)
    {
        if (strcmp(name[i], s) == 0)
            return i;
    }

    return -1;
}

/* Print a path using predecessor information */
void printPath(int parent[], int destination)
{
    if (parent[destination] == -1)
    {
        printf("%s", name[destination]);
        return;
    }

    printPath(parent, parent[destination]);
    printf(" -> %s", name[destination]);
}

/* Read and validate a source/destination router */
int readRouter(char message[])
{
    char s[20];
    int index;

    printf("%s", message);
    scanf("%19s", s);

    index = findRouter(s);

    if (index == -1)
        printf("Router not found.\n");

    return index;
}

/* LINK STATE ROUTING: DIJKSTRA */
void linkState()
{
    int dist[MAX], visited[MAX], parent[MAX];
    int i, j, min, u, iteration = 0;
    int source, destination;

    source = readRouter("\nEnter Source Router: ");

    if (source == -1)
        return;

    destination = readRouter("Enter Destination Router: ");

    if (destination == -1)
        return;

    for (i = 0; i < N; i++)
    {
        dist[i] = INF;
        visited[i] = 0;
        parent[i] = -1;
    }

    dist[source] = 0;

    printf("\n========== DIJKSTRA'S ALGORITHM ==========\n");
    printf("Source Router: %s\n\n", name[source]);

    printf("%-12s %-12s", "Iteration", "Selected");

    for (i = 0; i < N; i++)
        printf("%-10s", name[i]);

    printf("\n");

    for (iteration = 1; iteration <= N; iteration++)
    {
        min = INF;
        u = -1;

        /* Select the unvisited router with minimum cost */
        for (i = 0; i < N; i++)
        {
            if (!visited[i] && dist[i] < min)
            {
                min = dist[i];
                u = i;
            }
        }

        if (u == -1)
            break;

        visited[u] = 1;

        /* Update neighbouring routers */
        for (j = 0; j < N; j++)
        {
            if (!visited[j] &&
                cost[u][j] < INF &&
                dist[u] + cost[u][j] < dist[j])
            {
                dist[j] = dist[u] + cost[u][j];
                parent[j] = u;
            }
        }

        printf("%-12d %-12s", iteration, name[u]);

        for (j = 0; j < N; j++)
        {
            if (dist[j] >= INF)
                printf("%-10s", "INF");
            else
                printf("%-10d", dist[j]);
        }

        printf("\n");
    }

    printf("\n========== LINK STATE RESULT ==========\n");

    if (dist[destination] >= INF)
    {
        printf("No path exists between %s and %s.\n",
               name[source], name[destination]);
        return;
    }

    printf("Source: %s\n", name[source]);
    printf("Destination: %s\n", name[destination]);

    printf("Shortest Path: ");
    printPath(parent, destination);

    printf("\nMinimum Cost: %d\n", dist[destination]);

    printf("\nFinal Shortest Distances from %s:\n", name[source]);

    for (i = 0; i < N; i++)
    {
        if (dist[i] >= INF)
            printf("%s = INF\n", name[i]);
        else
            printf("%s = %d\n", name[i], dist[i]);
    }
}

int main()
{
    int edges, i, u, v, weight;
    char first[20], second[20];

    printf("========================================\n");
    printf("       LINK STATE ROUTING\n");
    printf("========================================\n");

    printf("Enter Number of Routers (maximum %d): ", MAX);
    scanf("%d", &N);

    if (N < 1 || N > MAX)
    {
        printf("Invalid number of routers.\n");
        return 1;
    }

    /* Enter router names */
    printf("\nEnter Router Names:\n");

    for (i = 0; i < N; i++)
    {
        int j;

        printf("Router %d: ", i + 1);
        scanf("%19s", name[i]);

        for (j = 0; j < i; j++)
        {
            if (strcmp(name[i], name[j]) == 0)
            {
                printf("Router names must be unique.\n");
                return 1;
            }
        }
    }

    /* Initialize graph */
    for (i = 0; i < N; i++)
    {
        int j;

        for (j = 0; j < N; j++)
            cost[i][j] = (i == j) ? 0 : INF;
    }

    printf("\nEnter Number of Edges (maximum %d): ",
           N * (N - 1) / 2);
    scanf("%d", &edges);

    if (edges < 0 || edges > N * (N - 1) / 2)
    {
        printf("Invalid number of edges.\n");
        return 1;
    }

    /* Enter every edge and its cost */
    printf("\nEnter each edge as: Router1 Router2 Cost\n");
    printf("Example: a b 4\n");
    printf("Edges are undirected; costs must be non-negative.\n");

    for (i = 0; i < edges; i++)
    {
        printf("Edge %d: ", i + 1);
        scanf("%19s %19s %d", first, second, &weight);

        u = findRouter(first);
        v = findRouter(second);

        if (u == -1 || v == -1 || u == v || weight < 0 ||
            weight >= INF || cost[u][v] != INF)
        {
            printf("Invalid edge. Enter valid, unique routers and cost.\n");
            return 1;
        }

        cost[u][v] = weight;
        cost[v][u] = weight;
    }

    linkState();

    return 0;
}
```

## 2. Program Explanation

1. **Header Files:** `stdio.h` is used for input/output operations, and `string.h` is used for comparing router names.

2. **Global Variables:**
   - `MAX` defines the maximum number of routers.
   - `INF` represents infinity or an unreachable router.
   - `name[][]` stores router names.
   - `cost[][]` stores the cost between routers.
   - `N` stores the total number of routers.

3. **findRouter():** Finds the index of a router by comparing its name with the stored router names.

4. **readRouter():** Accepts the source and destination router names and checks whether they exist.

5. **printPath():** Uses recursion and the parent array to display the shortest path from source to destination.

6. **Initialization:** The `dist[]` array is initialized to `INF`, the `visited[]` array is initialized to `0`, and the `parent[]` array is initialized to `-1`. The source router's distance is set to `0`.

7. **Selecting Router:** The algorithm selects the unvisited router having the minimum distance from the source.

8. **Updating Distances:** It checks all neighbouring routers and updates their distances if a shorter path is found.

   `New Distance = Distance to Current Router + Link Cost`

9. **Visited Array:** Once a router is selected, its `visited` value becomes `1`, meaning its shortest distance has been finalized.

10. **Shortest Path:** The `parent[]` array stores the previous router in the shortest path. The `printPath()` function uses this information to display the complete path.

11. **Minimum Cost:** The program displays the shortest path, minimum cost and final shortest distances from the selected source router.

12. **Main Function:** Accepts router names, number of edges and link costs, initializes the network and calls the Link State Routing algorithm.

## 3. Conclusion

The Link State Routing algorithm was implemented successfully using Dijkstra's algorithm. It calculates the shortest path between a selected source and destination router by selecting the router with the minimum tentative distance and updating the distances of its neighbouring routers.