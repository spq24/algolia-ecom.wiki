## Question 1:

Hey George,

No problem at all, glad to help! I'll answer your questions one by one below and any other questions you have let me know.

**What is an index?**
An index is where the data that you want to be searchable is stored. It's a way of storing data that is optimized for search operations. Storing data in an index is one of the ways that Algolia makes our search really fast. It would be a lot slower if it was stored in a regular transactional database. 

**What are records?**
A record is an individual piece of data that is added to an index, which in turn is what will make that record show up in search results. You can think of it as a single row in a database (or a single row in a spreadsheet). Records are also referred to as objects in our documentation. The way a record/object is represented is as JSON so it'll look like this: { "key": "value" } and the record can have as many or as few attributes as you want (this does affect how much you are charged though). 

**Metrics For Custom Ranking:**
I'm going to give you an overview answer here for what generally works and then we can work together to understand what's going to work best for your business. Also, this is something that can and will get better over time after we implement Algolia search and look at the analytics we will be able to work together to further refine the custom ranking metrics. 

Our ranking algorithm takes care of the contextual part of search (matching keywords, geolocation, etc.) and the custom ranking is designed to help you highlight your best and most valuable products to help you reach business goals. 

These metrics can be any numeric or boolean attribute. Some of the most common metrics are: number of sales, views, likes, rating, release date. You can add your own custom metrics too, for instance, you could add a "bump" attribute to your higher-margin products and give it a numeric value that will allow you to give those higher-margin products a boost in the rankings.

Thank you,
Steve Quatrani

## Question 2:
Hey Matt,

Thank you for providing that feedback. Good or bad, all types of feedback help us improve the whole Algolia experience for our customers, which is our goal. I'll pass this feedback along to our product team. A member from that team may reach out to you about it. 

Meanwhile, maybe we can hop on a quick video call and I can run you through some of the improvements that were made with the new dashboard design and show you all the benefits of the new design. Would you have some time for that next week? 

Thank you,
Steve Quatrani

## Question 3:
Hi Leo,

That's great to hear! No, there will not need to be a lot of development work. That's one of the core benefits of using Algolia vs. trying to roll your own search system. With Algolia you have a choice as to how you want to do things. I'll give you the lower code version of getting started since that seems to be what you are going for, but just so you know everything can be done via our API's if you would rather handle it with code. 

**High Level Overview:**
1. Create your account on Algolia [here](https://www.algolia.com/users/sign_up)
2. Create a new index by going to the Indices page and clicking the New dropdown menu towards the upper left. Then click "Index"
3. Import your data to the index you just created by either uploading a file (CSV or JSON are the most common file formats) or manually create the entries.
4. Configure searchable attributes, relevance settings, and other settings for your index in the configuration tab on the index page. 
5. Integrate Algolia into your app. We have a lot of different client libraries and UI widgets ([link here](https://www.algolia.com/doc/)) that can be used, which makes this process a lot faster and easier. 
6. You are done! 

End to end it can take as little as an hour to implement depending on how much data you have and how much you want to customize the settings. 

Thank you,
Steve Quatrani