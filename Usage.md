Learn the basics of working with Wallet UI components.

# Quickstart

After [installation](https://github.com/ishaan-puniani/wallet-statistics/wiki/Installation), you can import any Wallet UI component and start playing around. For example how to implement Balance chart in your react application - 

![image](https://github.com/ishaan-puniani/wallet-statistics/assets/145637020/bfaadc97-bbba-4b8a-9b2e-e374056fb714)


`import WalletStatistics from '@ishaan-puniani/wallet-statistics';`

`const Component = () => {`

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
  `}, [startDate, endDate, getIncomeThemeConfig]);`

  `return (`
    `<div>`

    `</div>`
  `)`
`}`


