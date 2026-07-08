[Baidu Scraper](https://apify.com/ivanvs/baidu-scraper?fpr=data)

Scrape results from [Biadu](https://www.baidu.com/) easily with Baidu Scraper.

## About

Baidu, Inc. is a Chinese multinational technology company specializing in Internet services and artificial intelligence. It holds a dominant position in China's search engine market (via Baidu Search), and provides a wide variety of other internet services such as Baidu App (Baidu's flagship app for search and newsfeed), Baidu Baike (an online user created Wikipedia-like encyclopedia), iQIYI (a video streaming service), and Baidu Tieba (a keyword-based discussion forum similar to Reddit).

Besides its core internet search business, Baidu has diversified into several high-growth areas. The company is a player in autonomous driving (Baidu Apollo), and smart consumer electronics (Xiaodu). With over a decade of investment in artificial intelligence, Baidu is one of the few tech companies globally to offer a full-service AI stack, including software, chips, cloud infrastructure, foundation models, and applications.

## Why should you use it?

It provides the realtime scraping of products from Baidu, without requiring any other configuration and without any limits.

## How to use it?

Baidu Scraper has number of input parameters that can be used.

| Input parameter | Description | Required | Default value |
| --- | --- | --- | --- |
| query | Search that you want to execute | `true` | `Java Developer` |
| maxRecords | Maximum number of results that needs to be scraped | `false` | 100 |

### Examples

#### Input

Scrape search results for query "Java Developer" maxium 100 results:

```
{
  "query": "Java Developer",
  "maxRecords": 100
}
```

#### Output

```
{
  "id": 16,
  "title": "Java Development Freelance Jobs: Work Remote & Earn Online",
  "url": "http://www.baidu.com/link?url=hV0uvVTbppJgV8QW0PDXgvw3fOf_RrlPt2-542t2Wb10xcVUcBF4gNcakXh-zFLzmRP8uf4wie8yV1kvRZajZK",
  "targetUrl": "https://www.interviewbit.com/blog/java-developer/",
  "description": "What is <em>Java</em> <em>Developer</em>? Jobs Based on Skills As a Java Developer, you will have opportunities to work with more than 64,000 MNCs who have a massive percentage of their products either made or supported by <em>java</em> coded software. Though there has been a rise in the popularity of coding languag...",
  "source": "www.upwork.com/freelance-jobs/java..."
}
```

## Baidu Scraper data output

The output from Baidu Scraper is stored in the dataset. After the run is finished, you can download the dataset in various data formats (JSON, CSV, XML, RSS, HTML Table).

## ❓FAQ

### Do I need proxies to scrape search results from Baidu Scraper?

Proxy for this scraper is already preconfigured for optimal performance.

## Support

For more custom/simplify outputs or Bug report please contact the developer (support (at) getmediumdata.com) or report an issue.