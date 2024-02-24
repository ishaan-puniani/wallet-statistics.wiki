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
    walletStatisticsInstance.renderReportBalanceChart(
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

# Report Balance Chart

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/995dda58-5180-4da3-afbe-69c4aac3ecbd)

```javascript
import { useEffect, useRef } from 'react';
import WalletStatistics from '@ishaan-puniani/wallet-statistics';
import moment from 'moment';

const PartnerReportBalancePieChart = ({
  configuration,
}) => {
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

# Report Chart - bar/line

