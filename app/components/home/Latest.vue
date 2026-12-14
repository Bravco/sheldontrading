<template>
    <UPageSection
        title="Latest Articles"
        description="Some of my most recent thoughts on trading."
        :ui="{
            container: 'px-0 !pt-0 sm:gap-6 lg:gap-8',
            title: 'text-left text-xl sm:text-xl lg:text-2xl font-medium',
            description: 'text-left mt-2 text-sm sm:text-md lg:text-sm text-muted'
        }"
    >
        <UBlogPosts v-if="posts.length" orientation="vertical" class="lg:gap-y-4 gap-4">
            <UBlogPost
                v-for="post in posts"
                :key="post.path"
                orientation="horizontal"
                variant="naked"
                :to="post.path"
                v-bind="post"
                :authors="undefined"
                :ui="{
                    root: 'group relative lg:items-start lg:flex ring-0 hover:ring-0',
                    body: '!px-0',
                    header: 'hidden'
                }"
            >
                <template #footer>
                    <ULink
                        :to="post.path"
                        class="flex items-center text-sm font-medium text-primary"
                    >
                        Read Article
                        <UIcon
                            name="i-lucide-arrow-right"
                            class="size-4 text-primary transition-all opacity-0 group-hover:translate-x-1 group-hover:opacity-100"
                        />
                    </ULink>
                </template>
            </UBlogPost>
        </UBlogPosts>

        <div v-if="nextCount > 0" class="flex justify-start">
            <UButton
                :label="`Load ${nextCount} more`"
                color="neutral"
                variant="outline"
                trailing-icon="i-lucide-chevron-down"
                :loading="status === 'pending'"
                @click="loadMore"
            />
        </div>
    </UPageSection>
</template>

<script lang="ts" setup>
    const PAGE_SIZE = 3;
    const limit = ref(PAGE_SIZE);

    const { data, status } = await useAsyncData(
        "latest",
        async () => {
            const [blog, strategies, blogCount, strategiesCount] = await Promise.all([
                queryCollection("blog").order("date", "DESC").limit(limit.value).all(),
                queryCollection("strategies").order("date", "DESC").limit(limit.value).all(),
                queryCollection("blog").count(),
                queryCollection("strategies").count()
            ]);

            const merged = [...blog, ...strategies].sort((a, b) =>
                new Date(b.date as string).getTime() -
                new Date(a.date as string).getTime()
            );

            return {
                posts: merged.slice(0, limit.value),
                total: blogCount + strategiesCount
            };
        },
        { watch: [limit] }
    );

    const posts = computed(() => data.value?.posts ?? []);
    const remaining = computed(() => (data.value?.total ?? 0) - posts.value.length);
    const nextCount = computed(() => Math.min(PAGE_SIZE, remaining.value));

    function loadMore() {
        limit.value += PAGE_SIZE;
    }
</script>