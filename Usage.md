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
againInterval := schedulingCards.Again.ScheduledDays
hardInterval := schedulingCards.Hard.ScheduledDays
goodInterval := schedulingCards.Good.ScheduledDays
easyInterval := schedulingCards.Easy.ScheduledDays
```

# Update card after rating `Good`

```golang
card = schedulingCards.Good
```