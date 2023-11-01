Using [this csv](https://github.com/raphael27atm/fraud-risk-checker/blob/main/db/data/data.csv) with hypothetical transactional data, imagine that you are trying to understand if there is any kind of suspicious behavior.

#### 1 - Analyze the data provided and present your conclusions (consider that all transactions are made using a mobile device).

```ruby
Totals:
Total number of transactions: 3199
Total cards with chargebacks: 274
Total unique cards used: 2925
Total unique devices used: 1997
Number of transactions without device_id: 830
Total chargebacks: 391
Top 10 fraudulent users
User 11750: 25 chargebacks
User 91637: 19 chargebacks
User 79054: 15 chargebacks
User 96025: 13 chargebacks
User 78262: 12 chargebacks
User 75710: 10 chargebacks
User 7725: 7 chargebacks
User 21768: 6 chargebacks
User 17929: 6 chargebacks
User 99396: 5 chargebacks
``` 

Based on the provided numbers, here are some conclusions and insights that can be derived:

High Proportion of Transactions without Devices: With 830 transactions out of 3,199 total lacking a device_id, this means approximately 26% of all transactions don't have an associated device. This might be unusual and can indicate issues with data collection or potential fraudulent activities where individuals might be using methods to hide their device identity.

Chargeback Rate: Out of 3,199 total transactions, there were 391 chargebacks. This is a chargeback rate of approximately 12.2%. Depending on the industry average, this might be considered high and can indicate a potential problem with either the quality of the products/services provided or with fraudulent activities.

Card Reuse and Devices: There are 2,925 unique cards for 3,199 transactions, indicating that most cards are used just once, with a few being reused. However, there are fewer unique devices (1,997) compared to unique cards, suggesting that some devices are being used with multiple cards. This can be a sign of potential fraud, especially if one device is tied to multiple chargebacks.

Cards with Chargebacks: Out of 2,925 unique cards, 274 had chargebacks. This means that approximately 9.4% of all cards used resulted in a chargeback, which is another significant metric to consider.

Top Fraudulent Users: The top 10 users are responsible for a significant portion of the total chargebacks. For instance, the top user alone has 25 chargebacks. Keeping an eye on these users, or even restricting their transactions, can potentially reduce the total number of chargebacks.

Data Consistency Check: It might be worth noting that while there are 274 cards with chargebacks, the total number of chargebacks is 391. This suggests that some cards had multiple chargebacks.

In conclusion, it's clear that there are potential red flags, especially concerning the high chargeback rate and the number of transactions without a device_id. It would be crucial to delve deeper into these metrics and potentially implement enhanced fraud detection and prevention measures. Additionally, understanding the nature of the business, the industry standards, and having more contextual data would further refine these insights.

Script used to analyze

```ruby
require 'csv'

# Load data from CSV
transactions = CSV.read("transaction.csv", headers: true)

# Define helper hashes
cards_by_user = Hash.new { |hash, key| hash[key] = [] }
devices_by_user = Hash.new { |hash, key| hash[key] = [] }
chargebacks_by_user = Hash.new(0)
cards_with_chargebacks = []

# Process transactions
transactions.each do |transaction|
  user_id = transaction["user_id"]
  card_number = transaction["card_number"]
  device_id = transaction["device_id"]
  has_cbk = transaction["has_cbk"] == "TRUE"

  cards_by_user[user_id] << card_number unless cards_by_user[user_id].include?(card_number)
  devices_by_user[user_id] << device_id unless devices_by_user[user_id].include?(device_id)
  chargebacks_by_user[user_id] += 1 if has_cbk
  cards_with_chargebacks << card_number if has_cbk && !cards_with_chargebacks.include?(card_number)
end

# Calculate totals
total_cards_with_chargebacks = cards_with_chargebacks.count
total_unique_cards = cards_by_user.values.flatten.uniq.count
total_unique_devices = devices_by_user.values.flatten.uniq.count
transactions_without_device = transactions.count { |transaction| transaction["device_id"].to_s.strip.empty? }
total_chargebacks = chargebacks_by_user.values.sum
top_fraudulent_users = chargebacks_by_user.sort_by { |_, v| -v }.first(10)


# Display totals
puts "\nTotals:"
puts "Total number of transactions: #{transactions.length}"
puts "Total cards with chargebacks: #{total_cards_with_chargebacks}"
puts "Total unique cards used: #{total_unique_cards}"
puts "Total unique devices used: #{total_unique_devices}"
puts "Number of transactions without device_id: #{transactions_without_device}"
puts "Total chargebacks: #{total_chargebacks}"
puts "Top 10 fraudulent users"
top_fraudulent_users.each do |user_id, count|
  puts "User #{user_id}: #{count} chargebacks"
end
```

#### 2 - In addition to the spreadsheet data, what other data would you look at to try to find patterns of possible frauds?

`IP Address:` Understanding where transactions originate can help identify suspicious activities. For example, if a US-based card makes a purchase from a server in another country, it might be worth investigating.

`Billing/Shipping Address Mismatch:` A significant discrepancy between billing and shipping addresses can be a red flag.

`Failed Login Attempts:` Multiple failed login attempts followed by a successful one can be a sign of account takeover attempts.

`Changes in Personal Details:` Frequent changes to account information, especially if followed by a transaction, can be suspicious.

`User-Agent:` The type of browser, OS, and device used can provide insights. For instance, outdated software might be a red flag.

`MAC Address:` If available, it can help identify unique devices.

`Cookies and Session Data:` Helps in identifying repeat devices or if someone is using incognito modes excessively.
