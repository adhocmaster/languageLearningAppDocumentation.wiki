### 1. Finding an entity in a observable collection by id

    TEntity Find<TEntity>( ObservableCollection<TEntity> collection, long id ) where TEntity : BasicContent

#### Sample usage
                    contentManagementHelper
                        .Find<Sentence>(

                                Sentences,
                                sentenceId

                            );
### 2. Updating an entity in a observable collection

    void Update<TEntity>( ObservableCollection<TEntity> collection, TEntity updateEntity ) where TEntity : BasicContent

#### Sample usage
    
    contentManagementHelper.Update<Sentence>( Sentences, sentence );