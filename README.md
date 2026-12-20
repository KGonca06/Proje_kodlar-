#include <stdio.h>

#define MAX 50

typedef struct {
    int id;
    int arrival;
    int burst;
    int completion;
    int turnaround;
    int waiting;
    int completed;
} Process;

// FCFS algoritması
void FCFS(Process p[], int n) {
    int time = 0;
    float totalWaiting = 0;

    printf("\n========== FCFS ALGORITMASI ==========\n");
    printf("Islem sirasi: ");

    for (int i = 0; i < n; i++) {
        int selected = -1;

        for (int j = 0; j < n; j++) {
            if (!p[j].completed &&
                p[j].arrival <= time) {

                if (selected == -1 ||
                    p[j].arrival < p[selected].arrival) {
                    selected = j;
                }
            }
        }

        if (selected == -1) {
            time++;
            i--;
            continue;
        }

        printf("P%d ", p[selected].id);

        time += p[selected].burst;

        p[selected].completion = time;
        p[selected].turnaround =
            time - p[selected].arrival;

        p[selected].waiting =
            p[selected].turnaround - p[selected].burst;

        p[selected].completed = 1;

        totalWaiting += p[selected].waiting;
    }

    printf("\n\nPID\tAT\tBT\tCT\tTAT\tWT\n");

    for (int i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\t%d\t%d\n",
            p[i].id,
            p[i].arrival,
            p[i].burst,
            p[i].completion,
            p[i].turnaround,
            p[i].waiting);
    }

    printf("\nOrtalama bekleme suresi: %.2f\n",
        totalWaiting / n);
}

// SJF algoritması
void SJF(Process p[], int n) {
    int time = 0;
    int completed = 0;
    float totalWaiting = 0;

    printf("\n========== SJF ALGORITMASI ==========\n");
    printf("Islem sirasi: ");

    while (completed < n) {
        int selected = -1;

        for (int j = 0; j < n; j++) {
            if (!p[j].completed &&
                p[j].arrival <= time) {

                if (selected == -1 ||
                    p[j].burst < p[selected].burst) {
                    selected = j;
                }
            }
        }

        if (selected == -1) {
            time++;
            continue;
        }

        printf("P%d ", p[selected].id);

        time += p[selected].burst;

        p[selected].completion = time;
        p[selected].turnaround =
            time - p[selected].arrival;

        p[selected].waiting =
            p[selected].turnaround - p[selected].burst;

        p[selected].completed = 1;

        totalWaiting += p[selected].waiting;
        completed++;
    }

    printf("\n\nPID\tAT\tBT\tCT\tTAT\tWT\n");

    for (int i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\t%d\t%d\n",
            p[i].id,
            p[i].arrival,
            p[i].burst,
            p[i].completion,
            p[i].turnaround,
            p[i].waiting);
    }

    printf("\nOrtalama bekleme suresi: %.2f\n",
        totalWaiting / n);
}

int main() {
    Process fcfs[MAX], sjf[MAX];
    int n;

    printf("CPU SCHEDULING SIMULASYONU\n");
    printf("--------------------------\n");

    printf("Kac islem olacak? ");
    scanf("%d", &n);

    if (n < 1 || n > MAX) {
        printf("Islem sayisi 1 ile 50 arasinda olmalidir.\n");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        printf("\n%d. islem icin:\n", i + 1);

        fcfs[i].id = i + 1;

        printf("Gelis zamani: ");
        scanf("%d", &fcfs[i].arrival);

        printf("Calisma suresi: ");
        scanf("%d", &fcfs[i].burst);

        if (fcfs[i].arrival < 0 || fcfs[i].burst <= 0) {
            printf("Gecersiz zaman degeri!\n");
            return 1;
        }

        fcfs[i].completed = 0;
        sjf[i] = fcfs[i];
    }

    FCFS(fcfs, n);
    SJF(sjf, n);

    printf("\nSimulasyon tamamlandi!\n");

    return 0;
}
