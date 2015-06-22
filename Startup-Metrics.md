Taken from: http://techcrunch.com/2014/01/31/the-complete-quantitative-guide-to-judging-your-startup/

### Financial Metrics

**Monthly Revenue Growth**

_Take the current month’s revenue, subtract last month’s revenue, and then divide by last month’s revenue._

    var prevMonthRevenue = getRevenueByMonth(curDate.getMonth(), curDate.getYear());
    var curMonthRevenue = getRevenueByMonth(prevMonth.getMonth(), prevMonth.getYear());
    return (curMonthRevenue - prevMonthRevenue) / prevMonthRevenue;

A growth rate of 40 percent per month is very good.

**Revenue Run Rate**

_Take the revenues recognized in the most recent month and multiply by 12._

`return curMonthRevenue * 12`

**Margins**

_Gross margin is calculated as total revenue minus the “cost of goods sold” divided by the revenue. Net margin is similar, except we also subtract the total expenses of the business as well (except for taxes and a handful of other accounting line items)._

`(totalRevenue - costOfProductBuild) / totalRevenue`

For example, cloud storage and services companies can reach margins in the 90s, SAAS companies and other software businesses tend to be in the 70s, and hardware companies often struggle to get above 40 percent.

**Burn Rate and Runway**

_This is the operating loss per month. To calculate runway, take the amount of available capital and divide by the monthly burn rate to get the number of months until your start-up runs out of cash._

`capital/averageMonthlyExpenses`

These numbers show the efficiency of a business, the timeline for fundraising, and the need for capital. While startups are often run quite cheaply until their first fundraise, VCs will want to understand how you will increase your expenses to grow the business more quickly with any new infusion of capital. Lest anyone get the wrong impression, most investors expect their entire investment to be spent within 18–30 months. So if you’re asking for a fundraise of $10 million, but your monthly burn rate is $100,000, you must develop a very clear plan on how the burn rate is going to increase, and how that will propel the growth of the business.

### User Metrics

**Daily Active Users (DAU)**
**Monthly Active Users (MAU)**
**K-Value**

_Choose a time frame, such as one week. Take the number of users at the beginning of the week as a base. Now, track all invites that these users make to other people (for example, using an “Invite Your Friends” link). Aggregate the number of new users entering through this channel and then calculate the ratio of new users to old users and add 1. So, if you start with 1,000 users, and they bring on board 200 new users, we have a ratio of .2 + 1 (our base population) and that leads to a k-value of 1.2._

`totalUsers + (referralUsers/totalUsers)`

The k-value is a measure of virality... A value less than 1 means that the population is dying and will cease to exist. A value of 1 means that the population is stable. A value of 1.2 is strong, and a value of over 1.4 means incredible growth.

If you start with 1,000 users and have a k-value of 1.2 per week, after 30 weeks you will have about 200,000 users. But if you have a k-value of 1.4, you will have more than 17 million users within the same period. Growing at such a speed usually doesn’t last long, since old users are not as likely as new ones to bring additional users to the product (they already invited everyone!). However, some companies like Facebook and Snapchat have exhibited extremely high growth like this for an extended period of time, so it is certainly possible.

**Proportion of Mobile Traffic**

_Take the number of visits from mobile and divide by the total number of visits to your product._

`totalMobileVisitors/totalVisitors`

**Cohort Analysis and Churn**

_Take all of the users who joined a product in a given time frame (usually a week). Then calculate how many of these users engaged with the product over every successive week. Churn is slightly different and is calculated by taking the number of users who leave and dividing by the number of total users (regardless of start time)._

`var churn = lostUsers/totalUsers`

Cohort analysis is a metric by which we see the decay in user engagement. Users leave even the most sticky products for any number of reasons. First-week retention is probably the most immediately interesting number. For social media, 80 percent one-week churn is very high, 40 percent is good, and only 20 percent is phenomenal. For paid products like SaaS, churn and other conversion metrics tend to make more impact here rather than pure cohort analysis. SaaS churn in the low single digits (1–3 percent) is strong.

### User Acquisition and Marketing Metrics

Cost of Acquiring a Customer and Payback

_Take the amount spent on all forms of user acquisition (search engine marketing, content marketing, public relations, etc.) and divide by the number of new users within a given period. Thus, if we spent a total of $100,000 acquiring users, and we have 100 new users, we just paid $1000 per user (fully-blended)._

    var freeCAC = marketing/totalUsers;
    var paidCAC = advertising/totalUsers;
    var totalCAC = freeCAC+paidCAC;

This is the bread-and-butter of almost all subscription companies, but also applies to most other startups. We often express the number of free versus paid acquisitions as a ratio, since this can show if the growth of the user base is primarily organic. In general, the higher the ARPU – average revenue per user – the higher the cost of acquiring a customer can be. In social media, this number needs to be as low as possible (and can be near zero if growth is purely viral). In e-commerce, great CAC prices are around $30–$60 per user. Acquisition prices above that are not uncommon, but they do require more diligence. Prices above $200 are pretty rare in successful online businesses.

Another way to judge whether the CAC is reasonable is to calculate the payback time for a new user. In e-commerce, this is generally measured as the number of orders that need to be purchased to cover the cost of acquiring a customer. If the number of orders is one, that is fantastic – it means the customer is immediately profitable. For advertising-driven and freemium subscription startups, payback times of 3–6 months are good, and anything more than 18 months is likely going to be very hard to swallow.

**Net Promoter Score**

_Run a survey among your customers asking how likely it is that they will recommend (i.e. promote) your product to other people on a 1 to 10 scale. Promoters are those who give an answer of 9 or 10, and detractors are those that respond with a 1 or 2. Calculate the proportion of both groups as a total of the survey population. The net promoter score is the proportion of promoters minus the proportion of detractors. Thus, if 50 percent of your customers are promoters and 10 percent are detractors, your net score is 40._

`promoters/totalUsers - detractors/totalUsers`

NPSs of 50 are considered excellent, and companies like Amazon and Google generally hover around such numbers. However, scores as high as 80 or even 90 are possible. Businesses that inculcate such fervency in its customers are highly valuable, and should raise capital easily.

### Sales Metrics

**Magic Number**

_Take the net growth of subscription revenue over two quarters, multiply by 4, and then divide by the total spend on sales and marketing. So if in Q1 we had $200,000 in subscription revenue, and in Q2 we have $400,000, and we spent $300,000 in sales and marketing in Q1, we would have $400,000-$200,000, which is $200,000 net growth, multiplying by 4, we have $800,000, and dividing by our expenses, we have a ratio of 2.66._

`(4*(revenueByQuarter(1, 2013) + revenueByQuarter(2, 2013)))/salesExpenses + marketingExpenses`

> Sales and marketing effort attracts new customers in a quarter. The revenue then starts to show up in the financials as an increase in new subscription revenue (net of any churn), usually in the following quarter. The correct relationship to look at, is not the ratio of sales and marketing expense to revenue, but the ratio of sales and marketing expense (for a quarter) to the change in revenue for the following quarter. This makes intuitive sense as it maps to the business reality. You spend the cash and then build the annuity base in a way that only shows up in the financials over time.

> Looking at SaaS deals over the past ten year at Scale, we have found that a simple calculation is highly predictive of which companies have a profitable subscription business model and which ones do not. Take the change in subscription revenue between two quarters, annualize it (multiply by four), and divide the result by the sales and marketing spend for the earlier of the two quarters.  A result greater than 1x, has proven to be a compelling business investment, a result below .5x is a company that still has not figured out it’s model, and a result in between, is a deal that will probably get to success and cashflow breakeven but only in a relatively capital in-efficient way.

> - See more at: http://www.scalevp.com/magic-number-math#sthash.TEeRZo6V.dpuf

    var estimatedAnnualRevenueGrowth = (revenueByQuarter(2, 2013) - revenueByQuarter(1, 2013)) *4
    var q1Expenses = expensesByQuarter(1, 2013);
    return estimatedAnnualRevenueGrowth / (q1Expenses.get('marketing') + q1Expenses.get('sales'))

**Basket Size and Order Velocity**

_The average sales price (ASP) is the price of a typical order. Order velocity is the time it takes for a customer to make a repeat purchase._

For e-commerce businesses, these are among the most important metrics to calculate. There is no “best” answer regarding these metrics, but generally, the lower the ASP, the higher the velocity of sales needs to be to compensate.

**Average Sales Cycle**

_Take the date that a customer is first contacted, and then the date that they make their first purchase. The difference is the sales cycle. Average across all customers._

We tend to use average sales cycle for enterprise and subscription sales, whereas we use order velocity for e-commerce and other repeatable purchases. Sales to government and education institutions generally have the longest cycles, possibly two years or even longer. Sales to Fortune 500 businesses are shorter, generally 6–18 months depending on the product (for instance, software is easier to purchase than storage infrastructure). Converting a customer in a freemium model can take 18 months or more, but generally a cycle below one year is good.

**Long Term Value**

_This is the total value of a customer over the life of that customer’s relationship with the company._

### Market Metrics

**Total Addressable Market**

_This is the total amount of money spent in a startup’s defined space._

While incredibly important, there is a huge amount of fuzziness in any sort of market analysis. Startups may want to define themselves a certain way, and venture capitalists may have an entirely different market in mind when they analyze a startup. Generally speaking, markets greater than $1 billion are good, and any market definition that uses the word “trillion” is likely to get a laugh from a venture capitalist.

**Average Wallet Size**

_the total amount that a single customer can spend in a given period of time for a category of services (i.e. its budget)._

This metric is important because it gives a sense of the financial capabilities of your customers, and it allows a VC to judge how expensive your product is relative to a customer’s appetite. This number cuts both ways. Startups that charge a small amount compared to the average wallet size are just as risky as those that charge a very high proportion of the wallet size as their product’s price. You don’t generally want to be insignificant, nor do you want to be so large that you knock out an entire budget.