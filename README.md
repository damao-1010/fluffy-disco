# fluffy-disco
奶茶店
#include <stdio.h>

typedef struct {
    char name[30];
    float price;
}MilkTea;

int main()
{
    MilkTea menu[] = {
        { "原味奶茶", 12.0 },{ "珍珠奶茶", 15.0 },{ "芋泥奶茶", 13.0 },{ "橙汁",8.0 }
    };
    int menu_cnt = sizeof(menu) / sizeof(menu[0]);
    int choose;
    float sum = 0.0;

    while (1)
    {
        printf("----奶茶店管理系统----\n");
        printf("1.查看菜单\n");
        printf("2.点单\n");
        printf("3.查看总价\n");
        printf("4.退出\n");
        printf("输入选择：");
        scanf("%d", &choose);

        if (choose == 1)//触发菜单功能
        {
            printf("----奶茶店管理系统----\n");
            for (int i = 0;i < menu_cnt;i++)
            {
                printf("%d. %s %.2f元\n", i + 1, menu[i].name, menu[i].price);
            }
        }
        else if (choose == 2)
        {
            int id;
            int cnt = 0;
            printf("奶茶编号：");
            scanf("%d", &id);
            if (id<1 || id>menu_cnt)
            {
                printf("错误\n");
                continue;
            }
            printf("份数：");
            scanf("%d", &cnt);
            sum = sum + cnt * menu[id - 1].price;
        }
        else if (choose == 3)
        {
            printf("总价:%.2f\n",sum);
        }
        else if (choose == 4)
        {
            printf("谢谢惠顾\n");
            break;
        }
        else
        {
            printf("错误\n");
        }
    }
    return 0;
}
