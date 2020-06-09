Conversion of SQL (POSTGRE) code in PROC SQL statements to R in dplyr format

## Note : 
Code must be contained between "proc sql;" and "quit;"

# Select variables
What happened if all selected ?
```{sas}
proc sql;
 select * 
 ## from iris;
quit;
```

```{r}
iris
```

```{sas}
proc sql;
  select Species, Petal.Length, Sepal.Length
  from iris;
quit;
```

```{r}
iris %>%
  select(Species, Petal.Length, Sepal.Length)
```

# Create variables

Create only variables
```{sas}
proc sql;
  select Petal.Length * Petal.Width as petal_aera 
  from iris;
quit;
```

```{r}
iris %>%
  transmute(petal_aera = Petal.Length * Petal.Width)
```

Create and select
```{sas}
proc sql;
  select Species, Petal.Length * Petal.Width as petal_aera 
  from iris;
quit;
```

```{r}
iris %>%
  mutate(petal_aera = Petal.Length * Petal.Width) %>%
  select(Species, petal_aera)
```

# Summarize information
With Group By
```{sas}
proc sql;
  select Species, avg(Petal.Length) as moy
  from iris
  group by Species;
quit;
```

```{r}
iris %>%
  group_by(Species) %>%
  summarize(moy = mean(Petal.Length))
```
Without
```{sas}
proc sql;
  select count(*) as nb
  from iris;
quit;
```

```{r}
iris %>%
  summarize(nb = n())
```


# Filter
```{sas}
proc sql;
 select *
 from iris
 where Species = "setosa";
quit;
```

```{r}
iris %>%
  filter(Species == "setosa")
```

# Order
```{sas}
proc sql;
 select *
 from iris
 order by Petal.Length;
quit;
```

```{r}
iris %>%
arrange(Petal.Length)
```

# JOIN Clauses
# CREATE Clause
