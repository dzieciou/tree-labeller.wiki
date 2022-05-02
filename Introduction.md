Imagine you have a large pile of products, and you want to categorize those products by shop departments they can be found in. This can be a daunting task if you want to do it one by one. However, products live in groups, and often products from the same group can be found in the same department. For instance, Jack Daniel's and Johnnie Walker's whiskies both can be found in the Alcohols department. If we choose and label one product from *each* group manually, we can automatically label the remaining products. This can save us a lot of time and probably money! Especially, if you want to do it for many, many shops: locations of products and available departments vary from one shop to another. 

But... did I say labeling *each* group manually? There might still be many more groups than we can label manually. Fortunately,
groups of products are organized into larger groups, and again, products from those larger groups often tend to be located in the same department. Although, with certain exceptions. For instance, Jack Daniel's whisky and Cabernet Sauvignon wine are in the Alcohols department, but Guinness can be found in my grocery store in a different department, Beers. Even though whiskies, wines, and beers are in the same large group of alcoholic drinks.

![image](https://user-images.githubusercontent.com/7452788/166313140-0b737147-4eae-4504-aba8-527492d1cf0c.png)

So how do you choose products for manual labeling? And how do you infer automated labels from those manual labels?

Formalizing problem
-------------------

If ![f1] is a set of classes (labels or shop departments in our example), and ![f2] is a space of all possible products and product groups, then our goal is to find a classifier function ![f3]. This sounds like a [multiclass classification](https://en.wikipedia.org/wiki/Multiclass_classification) problem, although we are not necessarily going to use machine learning to solve it. 

Obviously, we have bent reality a bit by assuming that:

* each product can be found only in one department (otherwise that would be [multi-label classification](https://en.wikipedia.org/wiki/Multi-label_classification)), 
* and all products can be found in a considered grocery store.

We have the budget to manually label only ![f4] of ![f5] products, where ![f6] and ![f7] . 

Products are organized in categories that make up a taxonomy $$T$$. More formally, a taxonomy is a tree, where leaves stand 
for products and inner nodes are product categories.

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=$$\mathcal{Y}$$
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=$$\mathcal{X}$$
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=$$f:\mathcal{X}\to\mathcal{Y}$$
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=$$n$$
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=$$m$$
[f6]: https://latex.codecogs.com/svg.latex?\Large&space;m=\vert\mathcal{X}\vert
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=$$n\llm$$