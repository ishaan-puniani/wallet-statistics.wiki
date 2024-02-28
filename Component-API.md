# Partner Balance Chart

API reference docs for the Partner Balance Chart component. Learn about the props and other APIs of this exported module.

## Import

```javascript
import WalletStatistics from '@ishaan-puniani/wallet-statistics';

/* WalletStatistics.renderPartnerBalancesChart*/

```

## Props

Props of the [Partner Balance Chart](https://github.com/ishaan-puniani/wallet-statistics/wiki/Component-API#props) component are also available.

| Name           | Type    | Default | Description |
| -------------- | ------- | ------- | ----------- |
| credentials    | object  |   -     | [wallet](https://github.com/ishaan-puniani/wallet-statistics/wiki/Installation#wallet-credentials)|
| UserId         | string  |   -     | tenant id of logged in user |
| chartOptions   | object  |   -     | [options](https://echarts.apache.org/en/option.html)  and e.g, [Partner Balance Chart](https://github.com/ishaan-puniani/wallet-statistics/wiki/Component-API#props) |
| currency       | string  |   -     | e.g., INR, USD, etc  |
| amountType     | string  |   -     | amount or virtual  |


# Partner Balance Report Chart

API reference docs for the Partner Balance Report Chart component. Learn about the props and other APIs of this exported module.

## Import

```javascript
import WalletStatistics from '@ishaan-puniani/wallet-statistics';

/* WalletStatistics.renderReportBalanceChart */

```

## Props

Props of the [Partner Balance Report Chart](https://github.com/ishaan-puniani/wallet-statistics/wiki/Component-API#props-1) component are also available.

| Name              | Type    | Default | Description |
| ----------------- | ------- | ------- | ----------- |
| credentials       | object  |   -     | [wallet](https://github.com/ishaan-puniani/wallet-statistics/wiki/Installation#wallet-credentials)|
| UserId            | string  |   -     | tenant id of logged in user |
| chartOptions      | object  |   -     | [options](https://echarts.apache.org/en/option.html)  and e.g, [Partner Balance Chart](https://github.com/ishaan-puniani/wallet-statistics/wiki/Components#report-balance-chart) |
| currency          | string  |   -     | e.g., INR, USD, etc  |
| transactionTypes  | Array   |   -     | e.g, ['FOOD', 'PHONE'] |
| startDate         | Date    |   -     | YYYY-MM-DD, e.g., 2024-01-01 |
| endDate           | Date    |   -     | YYYY-MM-DD, e.g., 2024-01-31 |
| type              | string  | debit   | expected values - debit, credit and amount|
| group             | string  | monthly | expected values - daily, weekly, monthly, quaterly and yearly |
| includePrevious   | boolean | false   | true or false | 
| amountType        | string  | amount  | amount or virtual  |

