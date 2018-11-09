# Usage example

```
import { Calendar, defaultStyles } from 'react-native-inline-calendar';
...
<Calendar
  items={items}
  weekStartsOn={1}
  maxMonthsToScroll={3}
  weekMode
  initialDate={new Date()}
  minDate={new Date()}
  scrollable
  styles={{...defaultStyles, headerTitle: { textAlign: 'left' }}}
  />
```