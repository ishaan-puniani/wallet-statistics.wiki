Learn the basics of working with Wallet UI components.

# Quickstart

After [installation](https://github.com/ishaan-puniani/wallet-statistics/wiki/Installation), you can import any Wallet UI component and start playing around. For example how to implement Balance chart in your react application - 

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/bfaadc97-bbba-4b8a-9b2e-e374056fb714)


`import { useEffect, useRef } from 'react';`
`import WalletStatistics from '@ishaan-puniani/wallet-statistics';`

`const Component= () => {`
  `const partnerBalancesChartRef = useRef();`

  `const chartOptions = {`
    `tooltip: {`
      `show: false,`
      `trigger: 'item',`
    `},`
    `legend: {`
      `show: false,`
    `},`
    `series: [`
      `{`
        `name: '',`
        `type: 'pie',`
        `radius: '80%',`
        `avoidLabelOverlap: true,`
        `itemStyle: {`
          `borderColor: '#fff',`
          `borderWidth: 2,`
        `},`
        `label: {`
          `formatter: (params: any) => {`
            `return `{name|${params.data.name}}\n{value|${params.percent}} %`;`
          `},`
          `minMargin: 5,`
          `edgeDistance: 5,`
          `lineHeight: 15,`
          `rich: {`
            `name: {`
              `fontSize: 15,`
              `color: 'inherit',`
            `},`
          `},`
        `},`
        `labelLine: {`
          `show: true,`
        `},`
        `data: [],`
      `},`
    `],`
  `};`

  `useEffect(() => {`
    `const walletStatisticsInstance = new WalletStatistics();`
    `const divElement = partnerBalancesChartRef.current;`
    `walletStatisticsInstance.renderReportBalanceChart(`
      `divElement,`
      `{`
        `credentials: config.walletCredentials,`
        `userId: 'DPK',`
        `currency: 'INR',`
        `transactionTypes: Object.keys(getIncomeThemeConfig),`
        `themeConfig: getIncomeThemeConfig,`
        `chartOptions,`
        `startDate: startDate,`
        `endDate: endDate,`
        `type: 'credit',`
        `group: interval,`
        `includePrevious: false,`
      `},`
    `);`
    `// eslint-disable-next-line`
  `}, [startDate, endDate, getIncomeThemeConfig]);`

  `const isLocationStats =`
    `window.location.pathname.includes('/stats');`

  `return (`
        `<div ref={partnerBalancesChartRef}></div>`
  `);`
`};`

`export default Component;`



