### Getting context data

Getting data from the database to view on a page, use this code most of the time.

``class EntryView(DetailView):
    template_name = 'blog/view_entry.html'
    model = Entry
    pk_url_kwarg = 'entry_id'``

    def get_context_data(self, **kwargs):
        context = super(EntryView, self).get_context_data(**kwargs)

        return context``

