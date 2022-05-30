# San SSR 与 San 版本号的对应

在 San-SSR 的 5.4.0 及以前，San-SSR 与 San 的版本是没有严格对应关系的。为了更好的明确 San-SSR 所支持的 San 版本，San-SSR 将在 5.4.0 之后进行版本的收敛。

## 规则：

1. San-SSR 自身功能保证前向兼容。
2. San-SSR 3.12.y 对应 san 3.12.z，以 minor 版本来对应。
3. 保证 patch 版本最大的 San-SSR 支持 patch 版本最大的 San。

## 历史版本

San-SSR 5.4.0 及以前已发布的版本将被标记为废弃，具体为：

[5.4.0](https://www.npmjs.com/package/san-ssr/v/5.4.0)
[5.3.1](https://www.npmjs.com/package/san-ssr/v/5.3.1)
[5.3.0](https://www.npmjs.com/package/san-ssr/v/5.3.0)
[5.2.0](https://www.npmjs.com/package/san-ssr/v/5.2.0)
[5.1.0](https://www.npmjs.com/package/san-ssr/v/5.1.0)
[4.9.2](https://www.npmjs.com/package/san-ssr/v/4.9.2)
[5.0.4](https://www.npmjs.com/package/san-ssr/v/5.0.4)
[5.0.3](https://www.npmjs.com/package/san-ssr/v/5.0.3)
[5.0.2](https://www.npmjs.com/package/san-ssr/v/5.0.2)
[5.0.1](https://www.npmjs.com/package/san-ssr/v/5.0.1)
[5.0.0](https://www.npmjs.com/package/san-ssr/v/5.0.0)
[5.0.0-beta.6](https://www.npmjs.com/package/san-ssr/v/5.0.0-beta.6)
[5.0.0-beta.5](https://www.npmjs.com/package/san-ssr/v/5.0.0-beta.5)
[5.0.0-beta.4](https://www.npmjs.com/package/san-ssr/v/5.0.0-beta.4)
[5.0.0-beta.3](https://www.npmjs.com/package/san-ssr/v/5.0.0-beta.3)
[5.0.0-beta.2](https://www.npmjs.com/package/san-ssr/v/5.0.0-beta.2)
[5.0.0-beta.1](https://www.npmjs.com/package/san-ssr/v/5.0.0-beta.1)
[4.10.0-beta.1](https://www.npmjs.com/package/san-ssr/v/4.10.0-beta.1)
[4.9.1](https://www.npmjs.com/package/san-ssr/v/4.9.1)
[4.9.0](https://www.npmjs.com/package/san-ssr/v/4.9.0)
[4.9.0-1](https://www.npmjs.com/package/san-ssr/v/4.9.0-1)
[4.9.0-0](https://www.npmjs.com/package/san-ssr/v/4.9.0-0)
[4.8.0](https://www.npmjs.com/package/san-ssr/v/4.8.0)
[4.7.1](https://www.npmjs.com/package/san-ssr/v/4.7.1)
[4.8.0-0](https://www.npmjs.com/package/san-ssr/v/4.8.0-0)
[4.7.0](https://www.npmjs.com/package/san-ssr/v/4.7.0)
[4.6.4](https://www.npmjs.com/package/san-ssr/v/4.6.4)
[4.6.3](https://www.npmjs.com/package/san-ssr/v/4.6.3)
[4.6.2](https://www.npmjs.com/package/san-ssr/v/4.6.2)
[4.6.1](https://www.npmjs.com/package/san-ssr/v/4.6.1)
[4.6.0](https://www.npmjs.com/package/san-ssr/v/4.6.0)
[4.5.0](https://www.npmjs.com/package/san-ssr/v/4.5.0)
[4.4.2](https://www.npmjs.com/package/san-ssr/v/4.4.2)
[4.4.1](https://www.npmjs.com/package/san-ssr/v/4.4.1)
[4.4.0](https://www.npmjs.com/package/san-ssr/v/4.4.0)
[4.3.0](https://www.npmjs.com/package/san-ssr/v/4.3.0)
[4.2.0](https://www.npmjs.com/package/san-ssr/v/4.2.0)
[4.1.1](https://www.npmjs.com/package/san-ssr/v/4.1.1)
[4.1.0](https://www.npmjs.com/package/san-ssr/v/4.1.0)
[4.0.3](https://www.npmjs.com/package/san-ssr/v/4.0.3)
[4.0.2](https://www.npmjs.com/package/san-ssr/v/4.0.2)
[4.0.1](https://www.npmjs.com/package/san-ssr/v/4.0.1)
[4.0.0](https://www.npmjs.com/package/san-ssr/v/4.0.0)

## 新版本起点

5.4.0 的下一个版本为 3.12.0。后续将按照新规则从 3.12.0 开始迭代。

## tag

版本对应的 tag 格式也发生了变化，从 `v${version}` 改为了 `nv${version`，用于区分新旧两个版本策略。

也即 `v5.4.0` 与 `nv3.12.0`