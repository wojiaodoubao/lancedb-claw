## ContextLake Spec
ContextLake

## Coding Abstraction
```Rust
/// ResourceEntity是对ContextLake中资源的统一抽象。
trait ResourceEntity {
    // 当前resource的全局uri
    fn uri(&self) -> &URI;
    // 当前resource的摘要信息
    fn summary(&self) -> (&str, Option<Vec<float64>>);
    // 当前resource的描述信息
    fn description(&self) -> (&str, Option<Vec<float64>>);
}

/// ContextObject是对上下文元素的统一抽象。
trait ContextObject: ResourceEntity {
    /// 返回当前context object的全部内容。
    fn content(&self) -> Option<Bytes>;
}

/// Context是ContextObject的容器，是对resource、skill、memory、history的统一抽象。
///
/// Context可以表示：
/// - 一个文件
/// - 一个目录
/// - 一个向量数据库
/// - 一个图数据库
/// - 一个git仓库
/// - Search Engine
/// - 企业Wiki
trait Context: ResourceEntity {
    /// 通过语义检索，寻找与query最相关的ContextObject，返回结果按得分从大到小排序，limit表示召回上限。
    fn retrieve(&self, query: &Query, limit: Option<usize>) -> Vec<(ContextObject, float64)>;

    /// 在当前Context下查找指定uri对应的资源。
    fn get(&self, uri: Vec<&str>) -> Option<ResourceEntity>;

    /// 插入一条ContextObject到Context中。插入操作可能修改summary & description。
    fn insert(&mut self, object: ContextObject) -> Option<Vec<&str>>;

    /// 在当前Context下一级增加一个Context，返回被添加Context的uri。
    fn add(&mut self, context: Context) -> Option<Vec<&str>>;

    /// 在当前Context下（也就是以当前Context为根）移除指定uri的资源。
    fn remove(uri: Vec<&str>) -> Option<ResourceEntity>;

    /// 更新uri指定Context的摘要、描述和内容。
    fn update(&mut self, uri: Vec<&str>, summary: Option<String>, description: Options<String>, content: Option<Bytes>) -> ResourceEntity;
}

/// 查询可以是向量、文本或多模数据
enum Query {
    Vector(Vec<float64>),
    Text(String),
    Image(Bytes),
    Video(Bytes),
    Audio(Bytes),
    Radar(Bytes),
    Others((Bytes, String))
}

/// ContextLake的记忆抽象。
trait Memory: Context {

}

/// ContextLake的技能抽象。
trait Skill: Context {

}

/// ContextLake的知识库抽象。
trait Resource: Context {

}

/// ContextLake的History抽象。
trait History: Context {

}
```