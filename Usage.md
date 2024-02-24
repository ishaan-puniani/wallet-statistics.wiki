Learn the basics of working with Wallet UI components.

# Quickstart

After [installation](https://github.com/ishaan-puniani/wallet-statistics/wiki/Installation), you can import any Wallet UI component and start playing around. For example how to implement Balance chart in your react application - 

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/bfaadc97-bbba-4b8a-9b2e-e374056fb714)


 ```javascript
    import Card from '@mui/material/Card';
import CardContent from '@mui/material/CardContent';
import { useEffect, useRef } from 'react';
import useCardStyles from 'src/view/shared/styles/UseCardStyles';
import WalletStatistics from '@ishaan-puniani/wallet-statistics';
import config from 'src/config';
import { useSelector } from 'react-redux';
import styled from 'styled-components';
import accountsViewSelectors from 'src/modules/accounts/view/accountsViewSelectors';
import getBalancesSelectors from 'src/modules/metadata/getBalances/getBalancesSelectors';

const MonthlyIncomePieChartSection = () => {
  const classes = useCardStyles();
  const partnerBalancesChartRef = useRef();

  const getIncomeThemeConfig = useSelector(
    getBalancesSelectors.selectIncomeThemeConfig,
  );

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

  const { startDate, endDate } = useSelector(
    accountsViewSelectors.selectDateRange,
  );

  const interval = useSelector(
    accountsViewSelectors.selectInterval,
  );

  useEffect(() => {
    const walletStatisticsInstance = new WalletStatistics();
    const divElement = partnerBalancesChartRef.current;
    walletStatisticsInstance.renderReportBalanceChart(
      divElement,
      {
        credentials: config.walletCredentials,
        // todo : need to pass current user
        userId: 'DPK',
        currency: 'INR',
        transactionTypes: Object.keys(getIncomeThemeConfig),
        themeConfig: getIncomeThemeConfig,
        chartOptions,
        startDate: startDate,
        endDate: endDate,
        type: 'credit',
        group: interval,
        includePrevious: false,
      },
    );
    // eslint-disable-next-line
  }, [startDate, endDate, getIncomeThemeConfig]);

  const isLocationStats =
    window.location.pathname.includes('/stats');

  return (
    <Wrapper>
      <Card
        className={classes.root}
        style={{
          height: isLocationStats ? '714px' : '383px',
          paddingTop: isLocationStats ? '20px' : '',
        }}
      >
        <CardContent>
          {!isLocationStats && (
            <div className="heading">
              Monthly Income Graph
            </div>
          )}
          <div
            style={{
              height: isLocationStats ? '714px' : '383px',
            }}
            ref={partnerBalancesChartRef}
          ></div>
        </CardContent>
      </Card>
    </Wrapper>
  );
};

const Wrapper = styled.div`
  .echarts-for-react {
    height: 80% !important;
  }
  .heading {
    color: #303030;
    font-family: Poppins;
    font-size: 16px;
    font-weight: 500;
    margin-bottom: 30px;
    margin-left: 20px;
  }
`;

export default MonthlyIncomePieChartSection;

```



