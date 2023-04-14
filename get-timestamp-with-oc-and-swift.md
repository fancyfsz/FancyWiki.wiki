```
- (NSString *) getFormattedTimeStamp
{
  NSDate *date = [NSDate date];
  NSTimeInterval timeStamp = [date timeIntervalSince1970];
  NSString *formattedTimeStamp = [NSString stringWithFormat:@"%.1f", timeStamp];
  return formattedTimeStamp;
}
```

```
func getFormattedTimeStamp(date: Date) -> String
{
  let timeStamp = date.timeIntervalSince1970
  let formattedTimeStamp = String(format: "%.1f", timeStamp)
  return formattedTimeStamp
}
```