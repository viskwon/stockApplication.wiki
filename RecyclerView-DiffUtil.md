 RecyclerView 에서 DiffUtil 사용
 AsyncListDiffer 가 submitList 시의 데이터를 가지고 있다가 다시 submitList 가 되면 기존의 데이터와 새 데이터를 비교하도록 Callback 을 보내줌
 아래 두 함수가 true 일 때만 bind 가 다시되어 데이터를 그리게됨.
 https://github.com/viskwon/stockApplication/commit/9cced4215e2275ffe4ce1a2264be098e2b722c14
    

    class StockListDiffCallback :
        DiffUtil.ItemCallback<Stock>() { // DiffUtil use these method to acquire datas are changed.

        override fun areItemsTheSame(oldItem: Stock, newItem: Stock): Boolean {
            return oldItem.name == newItem.name
        }

        override fun areContentsTheSame(oldItem: Stock, newItem: Stock): Boolean {
            return oldItem == newItem
        }

    }



https://developer.android.com/codelabs/kotlin-android-training-diffutil-databinding#8

DiffUtil

RecyclerView has a class called DiffUtil which is for calculating the differences between two lists.
DiffUtil has a class called ItemCallBack that you extend in order to figure out the difference between two lists.
In the ItemCallback class, you must override the areItemsTheSame() and areContentsTheSame() methods.

ListAdapter

To get some list management for free, you can use the ListAdapter class instead of RecyclerView.Adapter. However, if you use ListAdapter you have to write your own adapter for other layouts, which is why this codelab shows you how to do it.
To open the intention menu in Android Studio, place the cursor on any item of code and press Alt+Enter (Option+Enter on a Mac). This menu is particularly helpful for refactoring code and creating stubs for implementing methods. The menu is context-sensitive, so you need to place the cursor exactly to get the correct menu.