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