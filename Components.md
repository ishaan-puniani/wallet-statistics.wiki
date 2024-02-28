# Partner Balance Chart

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/bfaadc97-bbba-4b8a-9b2e-e374056fb714)

 ```javascript
import { useEffect, useRef } from 'react';
import WalletStatistics from '@ishaan-puniani/wallet-statistics';
import config from 'src/config';

const Component= () => {
  const partnerBalancesChartRef = useRef();

  const chartOptions = {
    tooltip: {
      show: false,
      trigger: 'item',
    },
    legend: {
      show: false,
    },
    series: [
      {
        name: '',
        type: 'pie',
        radius: '80%',
        avoidLabelOverlap: true,
        itemStyle: {
          borderColor: '#fff',
          borderWidth: 2,
        },
        label: {
          formatter: (params: any) => {
            return `{name|${params.data.name}}\n{value|${params.percent}} %`;
          },
          minMargin: 5,
          edgeDistance: 5,
          lineHeight: 15,
          rich: {
            name: {
              fontSize: 15,
              color: 'inherit',
            },
          },
        },
        labelLine: {
          show: true,
        },
        data: [],
      },
    ],
  };

  useEffect(() => {
    const walletStatisticsInstance = new WalletStatistics();
    const divElement = partnerBalancesChartRef.current;
    walletStatisticsInstance.renderPartnerBalancesChart(
      divElement,
      {
        credentials: config.walletCredentials,
        userId: 'ABC',
        chartOptions,
        currency: 'INR',
        amountType: 'amount',
      },
    );
  }, [config.walletCredentials]);

  return (
          <div ref={partnerBalancesChartRef}></div>
  );
};

export default Component;

```
Component API [Partner Balance Chart](https://github.com/ishaan-puniani/wallet-statistics/wiki/Component-API#partner-balance-chart)

**[⬆ Back to Top](#Partner-Balance-Chart)**

# Partner Balance Report Chart

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/995dda58-5180-4da3-afbe-69c4aac3ecbd)

```javascript
import { useEffect, useRef } from 'react';
import WalletStatistics from '@ishaan-puniani/wallet-statistics';
import moment from 'moment';

const PartnerReportBalancePieChart = () => {
  const partnerBalancesChartRef = useRef();

  const chartOptions = {
    tooltip: {
      show: false,
      trigger: 'item',
    },
    legend: {
      show: false,
    },
    series: [
      {
        name: '',
        type: 'pie',
        radius: '80%',
        avoidLabelOverlap: true,
        itemStyle: {
          borderColor: '#fff',
          borderWidth: 2,
        },
        label: {
          formatter: (params: any) => {
            return `{name|${params.data.name}}\n{value|${params.percent}} %`;
          },
          minMargin: 5,
          edgeDistance: 5,
          lineHeight: 15,
          rich: {
            name: {
              fontSize: 15,
              color: 'inherit',
            },
          },
        },
        labelLine: {
          show: true,
        },
        data: [],
      },
    ],
  };
  const startDate = moment(new Date())
    .startOf('month')
    .format('YYYY-MM-DD');

  const endDate = moment(new Date())
    .endOf('month')
    .format('YYYY-MM-DD');

  useEffect(() => {
    if (credentials) {
      const walletStatisticsInstance =
        new WalletStatistics();
      const divElement = partnerBalancesChartRef.current;
      walletStatisticsInstance.renderReportBalanceChart(
        divElement,
        {
          credentials,
          userId: 'ABC',
          currency: 'INR',
          chartOptions,
          transactionTypes: ['FOOD', 'PHONE'],
          startDate,
          endDate,
          type: 'debit',
          group: 'monthly',
          includePrevious: false,
        },
      );
    }
  }, [credentials]);

  return <div ref={partnerBalancesChartRef as any} />;
};

export const PartnerReportBalancePieChart;

```

Component API [Partner Balance Report Chart](https://github.com/ishaan-puniani/wallet-statistics/wiki/Component-API#partner-balance-report-chart)

**[⬆ Back to Top](#Partner-Balance-Chart)**

# Report Chart - bar/line

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/102d4a1e-c1e4-4286-906c-a096603d8394)

basic configurations - 

```javascript
const chartThemeConfig = {
  Income: "green",
  Expense: "red",
};

const transactionType = [
  {
    type: "debit",
    label: "Expense",
    transactionType: "Expense",
  },
  {
    type: "credit",
    label: "Income",
    transactionType: "Income",
  },
];
```

```javascript
import WalletStatistics from '@ishaan-puniani/wallet-statistics';
import { useEffect, useRef } from 'react';
import moment from 'moment';

const lineChartOption: any = {
  tooltip: {
    show: true,
    trigger: 'axis',
  },
  legend: {
    show: false,
  },
  xAxis: [
    {
      type: 'category',
      // prettier-ignore
      data: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    },
  ],
  yAxis: [
    {
      type: 'value',
    },
  ],
  series: [],
};

const barChartOption: any = {
  tooltip: {
    show: true,
    trigger: 'axis',
  },
  legend: {
    left: true,
    icon: 'circle',
  },
  xAxis: [
    {
      type: 'category',
      // prettier-ignore
      data: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    },
  ],
  yAxis: [
    {
      type: 'value',
    },
  ],
  series: [],
};

const PartnerReportChart = () => {
  const startDate = moment(new Date())
    .startOf('year')
    .startOf('month')
    .format('YYYY-MM-DD');

  const endDate = moment(new Date())
    .endOf('year')
    .endOf('month')
    .format('YYYY-MM-DD');

  const partnerBalancesChartRef = useRef();

  useEffect(
    () => {
      if (credentials) {
        const walletStatisticsInstance =
          new WalletStatistics();
        const divElement = partnerBalancesChartRef.current;
        walletStatisticsInstance.renderReportChart(
          divElement,
          {
            credentials,
            userId: 'ABC',
            currency: 'INR',
            transactionTypes,
            themeConfig: chartThemeConfig,
            amountType: 'amount',
            chartType: 'bar',
            chartOptions: 'line'
                ? lineChartOption
                : barChartOption,
            startDate,
            endDate,
            group: 'monthly',
            includePrevious: false,
          },
        );
      }
    },
    [],
  );

  return <div ref={partnerBalancesChartRef as any} />;
};


export default PartnerReportChart;
```

Component API [Partner Report Chart](https://github.com/ishaan-puniani/wallet-statistics/wiki/Component-API#partner-report-chart)

**[⬆ Back to Top](#Partner-Balance-Chart)**

# Partner Mini Card

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/b103b5be-62d9-426f-a8bd-65d7f0dce252)


```javascript
import { useEffect, useRef } from 'react';
import WalletStatistics from '@ishaan-puniani/wallet-statistics';
import moment from 'moment';

const PartnerMiniCard= () => {
  const startDate = moment(new Date())
    .startOf('month')
    .format('YYYY-MM-DD');

  const endDate = moment(new Date())
    .endOf('month')
    .format('YYYY-MM-DD');

  const partnerBalancesChartRef = useRef();

  useEffect(
    () => {
      if (credentials) {
        const walletStatisticsInstance =
          new WalletStatistics();
        const divElement = partnerBalancesChartRef.current;
        walletStatisticsInstance.renderMiniTransactionTypeCard(
          divElement,
          {
            credentials,
            cardConfig: { label: "WIN", type: "credit" },
            userId: 'ABC',
            currency: 'INR',
            transactionType: 'WIN',
            amountType: 'amount',
            startDate,
            endDate,
            group: 'monthly',
            includePrevious: true,
          },
        );
      }
    },
    [credentials],
  );

  return (
    <div>
      <div ref={partnerBalancesChartRef as any} />
    </div>
  );
};


export default PartnerMiniCard;
```

Component API [Partner Mini Transaction Card](https://github.com/ishaan-puniani/wallet-statistics/wiki/Component-API#partner-mini-transaction-card)

**[⬆ Back to Top](#Partner-Balance-Chart)**