## MNE1.0 release plan


Phase           | Original plan | Updated plan  |   Realized
----------------|---------------|---------------|--------------
Feature Freeze  | 30th Mar 2014 | 1st Aug 2014  | 11th Aug 2014
Merge to stable | 30th Apr 2014 | 1st Nov 2014  |     -
Beta Release    | 7th May 2014  |       -       |     -
Final Release   | 1st Jun 2014  |       -       |     -


## MNE Browse Raw Qt 1.0

### Feature List: I/O
1. load / save raw data (select and apply bad channels)
2. load / save evoked data (select and apply bad channels)
3. load / save events
4. read / save projection (operator)

### Feature List: data processing
1. ~~overlap-add filtering~~
2. projection
3. compensation
4. averaging
5. covariance estimation

### Feature List: views
1. ~~average view~~
2. topoplot
3. plot per sensor
4. ~~butterfly plot~~

### Next Steps (not in prioritized order)
1. Class RawSettings
a. Restore Setting from QSettings object
b. In classes that use QSettings object (MainWindow,RawDelegate,RawModel), set newly set QSettings value so that they are stored in local environment
2. Introduce Options dialog to change all RawSettings in order to modify all parameters
3. Introduce MNEOperator creation dialog to apply each to a desired channel
4. Sort channels, show specific kind of channel only
5. ~~Add timeline below main View -> a new QAbstractItem-derived View needs to be introduced, using the same m_pRawModel object and showing the position of m_iCurScrollPosition within m_pRawModel->first()*sfreq and m_pRawModel->last()*sfreq~~
6. Add capability "apply bad channels" -> replace edited FiffInfo
7. Save filtered channels in new fiff file