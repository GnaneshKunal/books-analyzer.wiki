## Books with Most Editions

```scala
val booksWithMostEditions =
    rdd.map(x => (x.get("title"), 1))
      .reduceByKey(_ + _)
      .sortBy(_._2, ascending = false) //descending sort edition count

  booksWithMostEditions.take(5).foreach(println) //print top 5 books with most number of editions
```
First map the rdd to get title and create tuple(title, Edition count=1) and then create condensed tuple (title, edition count) where key is title by reducing the mapped data.

Then sort and show the data.
## Books with 5 star ratings
```scala
val booksWithFiveStarReviewerRatings = rdd.filter(_.get("reviewerRatings") == 5) 

  booksWithFiveStarReviewerRatings
    .take(5).foreach(x => println(x.get("title"))) //print first 5 book titles with 5 star rating
```

First filter rdd to get rows where reviewer ratings is 5  and show the data.

## Books with 1 star ratings
```scala
val booksWith1StarRatings = rdd
    .filter(_.get("reviewerRatings") == 1) //filter rdd to get rows where reviewer ratings is 1

  booksWith1StarRatings
    .take(5) foreach(x => println { 
    x.get("title")                //print first 5 book titles with 1 star rating
  })
```

## Books with No Ratings

```scala
val booksWithNoRatings = rdd
    .filter(_.get("reviewerRatings") != "")

  booksWithNoRatings.distinct.take(5)
    .foreach(x => println {
      x.get("title")
    })
```