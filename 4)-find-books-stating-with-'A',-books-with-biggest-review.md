## Find books starting with 'A'

```scala
val booksStartsWithA = rdd
    .filter(_.get("title").toString.charAt(0) == 'A') //filter rdd to get rows where book title start with a

  booksStartsWithA take 5 foreach(x => println { //print first 5 books whose name start with "A"
    x.getString("title")
  })
```

First Filter the RDD dataset of books' title contains 'A' as the first letter.
Then take few elements and print the title of the book.

## Find books with Biggest review

```scala
val booksWithBiggestReview = rdd 
    .map(x => (
      x.get("title"),
      x.get("review")
        .toString
        .split("\\W+").length
    ))

  booksWithBiggestReview.distinct.sortBy(_._2, ascending = false)
    .take(10).foreach(println)
```
Map the rdd dataset with a 2 Element tuple of `book title` and count the number of words present in the review. Then sort the data and show the output.