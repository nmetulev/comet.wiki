#PullToRefreshListView

PullToRefreshListViewis derived from the built in [ListView](https://msdn.microsoft.com/en-us/library/windows/apps/windows.ui.xaml.controls.listview.aspx) in the Universal Windows Platform. It enables the popular Pull To Refresh pattern.

##Syntax

``` xml
<c:PullToRefreshListView x:Name="listView"
                         ItemsSource="{x:Bind Items}"
                         RefreshRequested="listView_RefreshCommand"
                         PullProgressChanged="listView_PullProgressChanged"> 
                            
    <c:PullToRefreshListView.RefreshIndicatorContent>
        <Border HorizontalAlignment="Center"
                x:Name="refreshindicator"
                CornerRadius="30"
                Height="20"
                Width="20" ></Border>
    </c:PullToRefreshListView.RefreshIndicatorContent>
</c:PullToRefreshListView>

```

## Example

![PullToRefreshListView](http://i.imgur.com/JMHGw6A.gif)

## Members

All [ListView](https://msdn.microsoft.com/en-us/library/windows/apps/windows.ui.xaml.controls.listview.aspx) members are available. Additionally:

### Events

Event | Description
----- | -----------
PullProgressChanged |  Occurs when listview overscroll distance is changed
RefreshRequested | Occurs when the user has requested content to be refreshed


### Properties

Property (type) | Description
--------------- | -----------
OverscrollLimit (double) | Gets or sets the Overscroll Limit. Value between 0 and 1 where 1 is the height of the control. Default is 0.3
PullThreshold (double) | Gets or sets the PullThreshold in pixels for when Refresh should be Requested. Default is 100
RefreshCommand (ICommand) | Gets or sets the Command that will be invoked when Refresh is requested
RefreshIndicatorContent (object) | Gets or sets the Content of the Refresh Indicator


