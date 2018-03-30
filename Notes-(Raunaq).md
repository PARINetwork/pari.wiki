### Generate article list as CSV
```
PGPASSWORD=pari psql -U postgres -h 127.0.0.1 -d pari -c "COPY (select title, slug, url_path, language, first_published_at from article_article inner join wagtailcore_page on wagtailcore_page.id=article_article.page_ptr_id and live = true and language = 'en' AND wagtailcore_page.first_published_at> date '2018-02-28' AND wagtailcore_page.first_published_at< date '2018-04-01' order by first_published_at desc) TO STDOUT WITH CSV"
```

### Copying files from remote server to local machine
```
scp ubuntu@188.226.223.148:/tmp/articles.csv /Users/raunaq/Documents/PARI/
```