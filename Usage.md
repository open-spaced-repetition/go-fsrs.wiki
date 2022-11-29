# Create a new card

```golang
card := NewCard()
```

# Do a repeat

```golang
w := DefaultWeights()
now := time.Now()
schedulingCards := w.Repeat(&card, now)
```

# Show intervals for each rating

```golang
againInterval := schedulingCards[Again].Card.ScheduledDays
hardInterval := schedulingCards[Hard].Card.ScheduledDays
goodInterval := schedulingCards[Good].Card.ScheduledDays
easyInterval := schedulingCards[Easy].Card.ScheduledDays
```

# Update card after rating `Good`

```golang
card = schedulingCards[Good].Card
```